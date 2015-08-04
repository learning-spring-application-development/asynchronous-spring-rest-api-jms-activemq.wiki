Welcome to the asynchronous-spring-rest-api-jms-activemq wiki!

> In this project, Spring controller interact with JMS and ActiveMQ. There is a message producers, while at the other end the messages is expected asynchronously by a consumer> 

***

# What you’ll need
* A favorite text editor or IDE
* JDK 1.8 or later
* Maven 3.0+

***

# Dependencies (pom.xml)
The example is organized as a Maven project whose ## pom.xml file contains the following JMS dependencies that are needed:

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>com.asyncmessage.restapi</groupId>
	<artifactId>AsyncRestControllerActiveMQ</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>jar</packaging>

	<name>AsyncRestControllerActiveMQ</name>
	<url>http://maven.apache.org</url>

	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>1.2.5.RELEASE</version>
	</parent>
	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-jms</artifactId>
		</dependency>
		<dependency>
			<groupId>org.apache.activemq</groupId>
			<artifactId>activemq-broker</artifactId>
		</dependency>
		<dependency>
			<groupId>org.neo4j</groupId>
			<artifactId>neo4j-cypher-compiler-2.1</artifactId>
			<version>2.1.5</version>
		</dependency>
	</dependencies>

	<properties>
		<java.version>1.8</java.version>
	</properties>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>

</project>

***

## spring configuration (app-conf.xml)

<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:context="http://www.springframework.org/schema/context"
	xmlns:jms="http://www.springframework.org/schema/jms"
	xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
		http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-4.1.xsd
		http://www.springframework.org/schema/jms http://www.springframework.org/schema/jms/spring-jms-4.1.xsd">

	<context:component-scan base-package="com.asyncmessage.restapi" />

	<!-- =============================================== -->
	<!-- JMS Common, Define JMS connectionFactory -->
	<!-- =============================================== -->
	<!-- Activemq connection factory -->
	<bean id="amqConnectionFactory" class="org.apache.activemq.ActiveMQConnectionFactory">
		<!-- brokerURL, You may have different IP or port -->
		<constructor-arg index="0" value="tcp://localhost:61616" />
	</bean>

	<!-- Pooled Spring connection factory -->
	<bean id="connectionFactory"
		class="org.springframework.jms.connection.CachingConnectionFactory">
		<constructor-arg ref="amqConnectionFactory" />
	</bean>

	<!-- ======================================================= -->
	<!-- JMS Send, define default destination and JmsTemplate -->
	<!-- ======================================================= -->
	<!-- Default Destination Queue Definition -->
	<bean id="defaultDestination" class="org.apache.activemq.command.ActiveMQQueue">
		<!-- name of the queue -->
		<constructor-arg index="0" value="Send2Recv" />
	</bean>

	<!-- JmsTemplate Definition -->
	<bean id="jmsTemplate" class="org.springframework.jms.core.JmsTemplate">
		<property name="connectionFactory" ref="connectionFactory" />
		<property name="defaultDestination" ref="defaultDestination" />
	</bean>

</beans>

***

# App.java

package com.asyncmessage.restapi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.scheduling.annotation.EnableAsync;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
@SpringBootApplication
@EnableAsync
public class App {

	// http://localhost:8080/hello-world
	public static void main(String[] args) {
		SpringApplication.run(App.class, args);
	}
}

***

# Java Configuration (AppConfig.java)

package com.asyncmessage.restapi.config;

import org.springframework.boot.autoconfigure.EnableAutoConfiguration;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.ImportResource;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
@Configuration
@ComponentScan
@EnableAutoConfiguration
@ImportResource("classpath:app-conf.xml")
public class AppConfig {

}

***

# Controller (JmsMessageController.java)

package com.asyncmessage.restapi.controller;

import java.util.concurrent.Future;
import java.util.concurrent.atomic.AtomicLong;

import org.apache.log4j.Logger;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseBody;

import com.asyncmessage.restapi.messageservice.MessageService;
import com.asyncmessage.restapi.model.Greeting;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
@Controller
@RequestMapping("/hello-world")
public class JmsMessageController {
	private final static Logger LOGGER = Logger
			.getLogger(JmsMessageController.class);

	@Autowired
	private MessageService mySampleService;

	private static final String template = "Hello, %s!";
	private final AtomicLong counter = new AtomicLong();

	@RequestMapping(method = RequestMethod.GET)
	public @ResponseBody Greeting sayHello(
			@RequestParam(value = "name", required = false, defaultValue = "Stranger") String name)
			throws InterruptedException {

		Future<String> result = mySampleService.call();
		while (!(result.isDone())) {
			Thread.sleep(1); // 10-millisecond pause between each check
			System.out.println("Waiting for Long Process...");
		}
		System.out.println("Done!");
		mySampleService.generateReport();
		return new Greeting(counter.incrementAndGet(), String.format(template,
				name));
	}
}

***

# Service
## Interface MessageService.java

package com.asyncmessage.restapi.messageservice;

import java.util.concurrent.Future;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
public interface MessageService {

	public Future<String> call();

	public Future<String> generateReport();

}

***

## MessageServiceImpl.java

package com.asyncmessage.restapi.messageservice;

import java.util.concurrent.Future;

import org.apache.log4j.Logger;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.scheduling.annotation.Async;
import org.springframework.scheduling.annotation.AsyncResult;
import org.springframework.stereotype.Component;

import com.asyncmessage.restapi.receiver.JmsMessageReceiver;
import com.asyncmessage.restapi.sender.JmsMessageSender;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
@Component
public class MessageServiceImpl implements MessageService {
	private final static Logger LOGGER = Logger
			.getLogger(MessageServiceImpl.class);

	@Autowired
	private JmsMessageSender jmsMessageSender;

	@Autowired
	private JmsMessageReceiver jmsMessageReceiver;

	@Override
	@Async
	public Future<String> call() {
		try {
			jmsMessageSender.sendMessage("Ravi Kant Soni");
			System.out.println("Sleeping now...");
			Thread.sleep(10000);
			return new AsyncResult<String>("Hey");
		} catch (InterruptedException e) {
			e.printStackTrace();
			return null;
		}
	}

	@Override
	@Async
	public Future<String> generateReport() {
		try {
			Thread.sleep(15000);
		} catch (InterruptedException e) {
			e.printStackTrace();
		}
		String message = jmsMessageReceiver.receive().toString();
		System.out.println(message);
		return new AsyncResult<String>(message);
	}

}

***

# Model (Greeting.java)

package com.asyncmessage.restapi.model;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
public class Greeting {

	private final long id;
	private final String content;

	public Greeting(long id, String content) {
		this.id = id;
		this.content = content;
	}

	public long getId() {
		return id;
	}

	public String getContent() {
		return content;
	}
}

***

# Message Producer And Consumer
The class that sends the messages and acts as a producer encapsulates a JmsTemplate which is the central part of Spring’s message sending architecture. The class that receive the messages and acts as a receiver.

## Receiver

### JmsMessageReceiver.java

package com.asyncmessage.restapi.receiver;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
public interface JmsMessageReceiver {
	public Object receive();
}

### JmsMessageReceiverImpl.java

package com.asyncmessage.restapi.receiver;

import org.apache.log4j.Logger;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jms.core.JmsTemplate;
import org.springframework.stereotype.Service;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
@Service
public class JmsMessageReceiverImpl implements JmsMessageReceiver {
	private final static Logger LOGGER = Logger
			.getLogger(JmsMessageReceiverImpl.class);

	@Autowired
	private JmsTemplate jmsTemplate;

	@Override
	public Object receive() {
		return (Object) jmsTemplate.receiveAndConvert("Send2Recv");
	}
}

## Sender

### JmsMessageSender.java

package com.asyncmessage.restapi.sender;

import javax.jms.Destination;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
public interface JmsMessageSender {

	public void send(final Object Object);

	public void sendMessage(final String text);

	public void sendText(final String text);

	public void send(final Destination dest, final String text);

}

### JmsMessageSenderImpl.java

package com.asyncmessage.restapi.sender;

import javax.jms.Destination;
import javax.jms.JMSException;
import javax.jms.Message;
import javax.jms.Session;

import org.apache.activemq.command.ActiveMQQueue;
import org.apache.log4j.Logger;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jms.core.JmsTemplate;
import org.springframework.jms.core.MessageCreator;
import org.springframework.stereotype.Service;

/**
 * @author Ravi Kant Soni
 * @since Aug/04/2015 {@link learningspringapplicationdevelopment.com}
 */
@Service
public class JmsMessageSenderImpl implements JmsMessageSender {
	private final static Logger LOGGER = Logger
			.getLogger(JmsMessageSenderImpl.class);

	@Autowired
	private JmsTemplate jmsTemplate;

	public void send(final Object Object) {
		jmsTemplate.convertAndSend(Object);
	}

	/**
	 * send text to default destination
	 * 
	 * @param text
	 */
	public void sendMessage(final String text) {

		this.jmsTemplate.send(new MessageCreator() {
			@Override
			public Message createMessage(Session session) throws JMSException {
				Message message = session.createTextMessage(text);
				// set ReplyTo header of Message, pretty much like the concept
				// of email.
				message.setJMSReplyTo(new ActiveMQQueue("Recived to Send"));
				return message;
			}
		});
	}

	/**
	 * Simplify the send by using convertAndSend
	 * 
	 * @param text
	 */
	public void sendText(final String text) {
		this.jmsTemplate.convertAndSend(text);
	}

	/**
	 * Send text message to a specified destination
	 * 
	 * @param text
	 */
	public void send(final Destination dest, final String text) {
		this.jmsTemplate.send(dest, new MessageCreator() {
			@Override
			public Message createMessage(Session session) throws JMSException {
				Message message = session.createTextMessage(text);
				return message;
			}
		});
	}
}
