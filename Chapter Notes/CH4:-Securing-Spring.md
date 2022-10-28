# Securing Spring 

## 4.1 Enabling Spring Security 

> The very first step in securing your Spring application is to add the Spring Boot Security starter dependency to your build. In the project's `pom.xml` file, add the following `<dependency>` entry:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

> When the application starts, autoconfiguration will detect that Spring Security is in the classpath and will set up some basic security configuration.  
> [...]  
> You'll be prompted for authentication with an HTTP basic authentication dialog box. To get past it, you'll need to provide a username and password. The username is _user_. As for the password, it's randomly generated and written to the application log file.  
> [...]  
> [L]et's consider what kind of security autoconfiguration has provided.  
> By doing nothing more than adding the security starter to the project build, you get the following security features: 
> - All HTTP request paths require authentication
> - No specific roles or authorities are required
> - There's no login page
> - Authentication is prompted with HTTP basic authentication 
> - There's only one user; the username is _user_  
> 
> [...]  
> 
> You'll need to _at least_ configure Spring Security to do the following:  
> - Prompt for authentication with a login page, instead of an HTTP basic dialog box. 
> - Provide for multiple users, and enable a registration page so new Taco Cloud customers can sign up.
> - Apply different security rules for different request paths. The homepage and registration pages, for example, shouldn't require authentication at all. 

<br><br>

## 4.2 Configuring Spring Security

The below is a barebones Java-based Spring Security configuration: 

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.security.config.annotation.authentication.builders.AuthenticationManagerBuilder;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.annotation.web.configuration.WebSecurityConfigurerAdapter;

@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
        
    }

}
```

Now, whenever we navigate to `http://localhost:8080/`, (or any other path in the application) it will automatically redirect to `http://localhost:8080/login`: 

![login-form](../Images/login-form.png)

> The current task at hand, however, is to configure a user store that can handle more than one user.  
> [...] Spring Security offers several options for configuring a user store, including these: 
> - An in-memory user store
> - A JDBC-based user store
> - An LDAP-backed user store
> - A custom user details service  
> No matter which user store you choose, you can configure it by overriding [the] `configure()` method defined in the `WebSecurityConfigurerAdapter` configuration base class.

<br>

### 4.2.1 In-Memory User Store

> One place where user information can be kept is in memory. Suppose you have only a handful of users, none of which are likely to change. In that case, it may be simple enough to define those users as part of the security configuration. 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
        
        /*
         * In-Memory User Store
         */
        authenticationManagerBuilder
            .inMemoryAuthentication()
                .withUser("Augusto")
                .password("augustopassword")
                .authorities("ROLE_USER")
            .and()
                .withUser("Anastasia")
                .password("anastasiapassword")
                .authorities("ROLE_USER");
    }
}
```
> `AuthenticationManagerBuilder` employs a builder-style API to configure authentication details.  
> In this case, a call to the `inMemoryAuthentication()` method gives you an opportunity to specify user information directly in the security configuration itself.  
> Each call to `withUser()` starts the configuration for a user. The value given to `withUser()` is the username, whereas the password and granted authorities are specified with the `password()` and `authorities()` methods.  
> 
> [...]  
> 
> The in-memory user store is convenient for testing purposes or for very simple applications, but it doesn't allow for easy editing of users. If you need to add, remove, or change a user, you'll have to make the necessary changes and then rebuild and redeploy the application. 

<br>

### 4.2.2 JDBC-Based User Store

> User information is often maintained in a relational database, and a JDBC-based user store seems appropriate.   
> 
> The following shows how to configure Spring Security to authenticate against user information kept in a relational database with JDBC. 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
        
        @Autowired
        DataSource datasource;

        /*
         * JDBC-Based User Store
         */
        authenticationManagerBuilder
            .jdbcAuthentication()
                .dataSource(datasource);
    }
}
```
> The implementation of `configure()` calls `jdbcAuthentication()` on the given `AuthenticationManagerBuilder`. From there, you must also set the `DataSource` so that it knows how to access the database. The `DataSource` used here is provided by the magic of autowiring. 

##### Overriding The Default User Queries

> Although this minimal configuration will work, it makes some assumptions about your database schema. It expects that certain tables exist where user data will be kept. More specifically, the following snippet of code from Spring Security's internals shows the SQL queries that will be performed when looking up user details:

```java
//retrieves a user's username, password, and whether or not they're enabled. 
//This information is used to authenticate the user
public static final String DEF_USERS_BY_USERNAME_QUERY = 
    "select username,password,enabled " +
    "from users " +
    "where username = ?";

//looks up the user's granted authorities for authorization purposes
public static final String DEF_AUTHORITIES_BY_USERNAME_QUERY = 
    "select username, authority " +
    "from authorities " +
    "where username = ?";

//looks up authorities granted to a user as a member of a group
public static final String DEF_GROUP_AUTHORITIES_BY_USERNAME_QUERY = 
    "select g.id, g.group_name, ga.authority " + 
    "from groups g, group_members gm, group_authorities ga " +
    "where gm.username = ? " +
    "and g.id = ga.group_id " +
    "and g.id = gm.group_id";
```
> The first query retrieves a user's username, password, and whether or not they're enabled. This information is used to authenticate the user.  
> The next query looks up the user's granted authorities for authorization purposes.  
> The final query looks up authorities granted to a user as a member of a group. 
> 
> [...]  
> 
> [C]hances are your database doesn't look anything like this, and you'll want more control over the queries. In that case, you can configure your own queries. 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
        
        @Autowired
        DataSource datasource;

        /*
         * JDBC-Based User Store (configured queries)
         */
        authenticationManagerBuilder
            .jdbcAuthentication()
                .dataSource(datasource)
                .usersByUsernameQuery(
                        "select username, password, enabled from Users " + 
                        "where username = ?")
                .authoritiesByUsernameQuery(
                        "select username, authority from UserAuthorities " + 
                        "where username = ?");
    }
}
```
> In this case, you only override the authentication and basic authorization queries. But you can also override the group authorities query by calling `groupAuthoritiesByUsername()` with a custom query.  
> 
> When replacing the default SQL queries with those of your own design, it's important to adhere to the basic contract of the queries. All of them take the _username_ as their only parameter. The authentication query selects the username, password, and enabled status. The authorities query selects zero or more rows containing the username and a granted authority. The group authorities query selects zero or more rows, each with a group ID, a group name, and an authority. 

##### Working with Encoded Passwords

> [...] You can see that user passwords are expected to be stored in the database. The only problem with this is that if the passwords are stored in plain text, they're subject to the prying eyes of a hacker. But if you encode the passwords in the database, authentication will fail because it won't match the plaintext password submitted by the user.  
> To remedy this problem, you need to specify a password encoder by calling the `passwordEncoder()` method: 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {
        
        @Autowired
        DataSource datasource;

        /*
         * JDBC-Based User Store (configured for encoded passwords)
         */
        authenticationManagerBuilder
            .jdbcAuthentication()
                .dataSource(datasource)
                .usersByUsernameQuery(
                        "select username, password, enabled from Users " + 
                        "where username = ?")
                .authoritiesByUsernameQuery(
                        "select username, authority from UserAuthorities " + 
                        "where username = ?")
                .passwordEncoder(new StandardPasswordEncoder("53cr3t"));
    }
}
```
> The `passwordEncoder()` method accepts any implementation of Spring Security's `PasswordEncoder` interface. Spring Security's cryptogrophy module includes several such implementations: 
> - `BCryptPasswordEncoder`
> - `NoOpPasswordEncoder`
> - `Pbkdf2PasswordEncoder`
> - `SCryptPasswordEncover`
> - `StandardPasswordEncoder`   
> 
> The `PasswordEncoder` interface is rather simple: 

```java
public interface PasswordEncoder{
    String encode(CharSequence rawPassword);
    boolean matches(CharSequence rawPassword, String encodedPassword);
}
```
> No matter which password encoder you use, it's important to understand that the password in the database is never decoded. Instead the password that the user enters at login is encoded using the same algorithm, and it's then compared with the encoded password in the database. that comparison is performed in the `PasswordEncoder`'s `matches()` method.

<br>

### 4.2.3 LDAP-Backed User Store

> To configure Spring Security for ("Lightweight Directory Access Protocol" or) LDAP-based authentication, you can use the `ldapAuthentication()` method. This method is the LDAP analog to `jdbcAuthentication()`. 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {

        /*
         * LDAP-Backed User Store
         */
        authenticationManagerBuilder
            .ldapAuthentication()
                .userSearchFilter("(uid={0)")
                .groupSearchFilter("member={0}");
    }
}
```
> The `userSearchFilter()` and `groupSearchFilter()` methods are used to provide filters for the base LDAP queries, which are used to search for users and groups. By default, the base queries for both users and groups are empty, indicating that the search will be done from the root of the LDAP hierarchy.  
> But you can change that by specifying a query base: 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {

        /*
         * LDAP-Backed User Store with configured query base
         */
        authenticationManagerBuilder
            .ldapAuthentication()
                .userSearchBase("ou=people")
                .userSearchFilter("(uid={0)")
                .groupSearchBase("ou=groups")
                .groupSearchFilter("member={0}");
    }
}
```
> The `userSearchBase()` method provides a base query for finding users. Likewise, the `groupSearchBase()` method specifies the base query for finding groups. Rather than search from the root, this example specifies that users be searched for where the organizational unit is `"people"`. Groups should be searched for where the organizational unit is `"groups"`. 

#### Configuring Password Comparison
> The default strategy for authenticating against LDAP is to perform a bind operation, authenticating the user directly to the LDAP server. 
> 
> Another option is to perform a comparison operation.  
> This involves sending the entered password to the LDAP directory and asking the server to compare the password against a user's password attribute. Because the comparison is done within the LDAP server, the actual password remains secret.  
> 
> If you'd rather authenticate by doing a password comparison, you can declare so with the `passwordCompare()` method:

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {

        /*
         * LDAP-Backed User Store with configured query base and password comparison
         */
        authenticationManagerBuilder
            .ldapAuthentication()
                .userSearchBase("ou=people")
                .userSearchFilter("(uid={0)")
                .groupSearchBase("ou=groups")
                .groupSearchFilter("member={0}")
                .passwordCompare();
    }
}
```
> By default, the password given in the login form will be compared with the value of the `userPassword` attribute in the user's LDAP entry.


> If the password is kept in a different attribute, you can specify the password attribute's name with `passwordAttribute()`: 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {

        /*
         * LDAP-Backed User Store with configured query base and password comparison for non-standard
         * password attribute name
         */
        authenticationManagerBuilder
            .ldapAuthentication()
                .userSearchBase("ou=people")
                .userSearchFilter("(uid={0)")
                .groupSearchBase("ou=groups")
                .groupSearchFilter("member={0}")
                .passwordCompare()
                .passwordEncoder(new BCryptPasswordEncoder())
                .passwordAttribute("passcode");
    }
}
```
> [Above], you specify that the `passcode` attribute is what should be compared with the given password. Moreover, you also specify a password encoder. It's nice that the actual password is kept secret on the server when doing server-side password comparison. But the attempted password is still across the wire to the LDAP server and could be intercepted by a hacker. To precent that, you can specify an encryption strategy by calling the `passwordEncoder()` method. [The] password [is] encrypted using the `bcrypt` password hashing function. This assumes that the passwords are also encrypted using `bcrypt` in the LDAP server. 

#### Referring to a Remote LDAP Server

> By default, Spring Security's LDAP authentication assumes that the LDAP server is listening on `port 33389` on `localhost`. But if your LDAP server is on another machine, you can use the `contextSource()` method to configure the location: 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {

        /*
         * Remote LDAP-Backed User Store with configured query base and password comparison for non-standard
         * password attribute name
         */
        authenticationManagerBuilder
            .ldapAuthentication()
                .userSearchBase("ou=people")
                .userSearchFilter("(uid={0)")
                .groupSearchBase("ou=groups")
                .groupSearchFilter("member={0}")
                .passwordCompare()
                .passwordEncoder(new BCryptPasswordEncoder())
                .passwordAttribute("passcode")
                .contextSource()
                    .url("ldap://tacocloud.com:389/dc=tacocloud,dc=com");
    }
}
```
> The `contextSource()` method returns a `ContextSourceBuilder`, which, among other things, offers the `url()` method, which lets you specify the location of the LDAP server.

#### Configuring an Embedded LDAP Server

Spring Security provides an embedded LDAP server to authenticate against for cases in which an LDAP server is not available.  
>Instead of setting the URL to a remote LDAP server, you can specify the root suffix for the embedded server via the `root()` method:

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {

        /*
         * Embedded LDAP-Backed User Store with configured query base and password comparison for non-standard
         * password attribute name
         */
        authenticationManagerBuilder
            .ldapAuthentication()
                .userSearchBase("ou=people")
                .userSearchFilter("(uid={0)")
                .groupSearchBase("ou=groups")
                .groupSearchFilter("member={0}")
                .passwordCompare()
                .passwordEncoder(new BCryptPasswordEncoder())
                .passwordAttribute("passcode")
                .contextSource()
                    .root("dc=tacocloud,dc=com");
                    .ldif("classpath:src/main/resources/users.ldif");
    }
}
```


`users.ldif`:

```ldif
dn: ou=groups,dc=tacocloud,dc=com
objectclass: top
objectclass: organizationalUnit
ou: groups
dn: ou=people,dc=tacocloud,dc=com
objectclass: top
objectclass: organizationalUnit
ou: people
dn: uid=buzz,ou=people,dc=tacocloud,dc=com
objectclass: top
objectclass: person
objectclass: organizationalPerson
objectclass: inetOrgPerson
cn: Buzz Lightyear
sn: Lightyear
uid: buzz
userPassword: password
dn: cn=tacocloud,ou=groups,dc=tacocloud,dc=com
objectclass: top
objectclass: groupOfNames
cn: tacocloud
member: uid=buzz,ou=people,dc=tacocloud,dc=com
```