# Tutorial Simple Java Web Application Using Spring, MyBatis and ZK

This tutorial will explains how to build a simple Java Web Application using Spring, myBatis and ZK framework. The goal is to make an application that can manage user and be able to login into the system.

## Stack
* JDK 1.6
* Spring 3.2.0
* Maven 3.2.1
* MyBatis 1.2.2
* H2 Database 1.3.168
* ZK Framework 6.5.2

## Tools
* Eclipse IDE

## Step-by-step
***

### Create Maven Project
Open eclipse IDE and make sure you already have maven plugin installed. Click File -> New -> Maven Project and tick Create a simple project then click next. fill the artifact detail and click finish.

### Configure POM file
* Register Project Dependency

Register all dependencies needed by the project under the `<dependencies>` tag

* Define Build Plugin

### Create POJO

Create User entity

    package com.fajarachmad.tutorial.domain;
    
    public class User implements Serializable{
	
	private int id;
	private String username;
	private String password;
	private boolean active;
        
        //implement setter and getter
    }

### Create Entity Mapper
* Create Mapper Interface

        package com.fajarachmad.tutorial.mapper;

        public interface UserMapper {
	      
              public void insert(User user);
	      
              public List<User> findByExample(User example);	
        }

* Create [UserMapper.xml](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/resources/mappers/UserMapper.xml) to put sql operation

        `<mapper namespace="com.fajarachmad.tutorial.mapper.UserMapper">`

    the namespace should refer to the mapper interface

        `<insert id="insert" parameterType="com.fajarachmad.tutorial.domain.User">`

    the DML `<insert id="insert"` should be shame with method name on the interface mapper `public void insert(User user);`

    and the result map will map the row data from database into the java object.

        <resultMap type="com.fajarachmad.tutorial.domain.User" id="userResultMap">
		    <id property="id" column="id" javaType="int" jdbcType="NUMERIC" />
		    <result property="username" column="USER_NAME" javaType="String" jdbcType="VARCHAR" />
		    <result property="password" column="PASSWORD" javaType="String" jdbcType="VARCHAR" />
		    <result property="active" column="FLAG_ACTIVE" javaType="boolean" jdbcType="NUMERIC"/>
	    </resultMap>

### Create Service
* Create [UserService.java](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/java/com/fajarachmad/tutorial/service/UserService.java) interface

* Create [UserServiceImpl.java](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/java/com/fajarachmad/tutorial/service/impl/UserServiceImpl.java) as service implementation

          @Service
          @Transactional
          public class UserServiceImpl implements UserService{
               @Autowired
               private UserMapper userMapper;
          }

`@Service` annotation will tell spring that the class is a service and `@Autowired` annotation will create spring bean automatically when the application starting up. So, we don't need to create UserMapper instance manually. '@Transactional' annotation will manage the database session automatically.

### Create User Interface

* Create UI for User Search. Composer: [UserSearchComposer.java](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/java/com/fajarachmad/tutorial/composer/UserSearchComposer.java) UI: [user_search.zul](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/webapp/user_search.zul)

* Create UI for User Detail. Composer: [UserDetailComposer.java](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/java/com/fajarachmad/tutorial/composer/UserDetailComposer.java) UI: [user_detail.zul](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/webapp/user_detail.zul)

* Create UI for login. UI: [login.zul](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/webapp/login.zul)

### Database Init Script

* Create Init Database [schema.sql](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/resources/schema.sql)

* Create Init Data [test-data.sql](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/resources/test-data.sql)

### Create Spring Configuration

* Create Spring Configuration [applicationContext.xml](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/webapp/WEB-INF/applicationContext.xml)

* Create Security Configuration [applicationContext-security.xml](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/webapp/WEB-INF/applicationContext-security.xml)

### Configure [web.xml](https://github.com/rfajarachmad/tutorial-spring-webapp/blob/master/src/main/webapp/WEB-INF/web.xml)

## Run The Application