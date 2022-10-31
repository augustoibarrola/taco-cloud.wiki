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

### 4.2.4 Customizing User Authentication 

```java
package tacos.domain;

import java.util.Arrays;
import java.util.Collection;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;

import org.springframework.security.core.GrantedAuthority;
import org.springframework.security.core.authority.SimpleGrantedAuthority;
import org.springframework.security.core.userdetails.UserDetails;

import lombok.AccessLevel;
import lombok.Data;
import lombok.NoArgsConstructor;
import lombok.RequiredArgsConstructor;


@Data
//@RequiredArgsConstructor
@NoArgsConstructor(access=AccessLevel.PRIVATE, force=true)
@Entity
public class User implements UserDetails {
    
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private static final long serialVersionUID = 1L;


    private final String username;
    private final String password;
    private final String fullname;
    private final String street;
    private final String city;
    private final String state;
    private final String zip;
    private final String phoneNumber;
    
    
    
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {

        return Arrays.asList(new SimpleGrantedAuthority("ROLE_USER"));
        
    }

    @Override
    public String getPassword() {
        // TODO Auto-generated method stub
        return null;
    }

    @Override
    public String getUsername() {
        // TODO Auto-generated method stub
        return null;
    }

    @Override
    public boolean isAccountNonExpired() {
        // TODO Auto-generated method stub
        return true;
    }

    @Override
    public boolean isAccountNonLocked() {
        // TODO Auto-generated method stub
        return true;
    }

    @Override
    public boolean isCredentialsNonExpired() {
        // TODO Auto-generated method stub
        return true;
    }

    @Override
    public boolean isEnabled() {
        // TODO Auto-generated method stub
        return true;
    }

}
```
```java
package tacos.repository;

import org.springframework.data.repository.CrudRepository;

import tacos.domain.User;

public interface UserRepository extends CrudRepository<User, Long> {

    User findByUsername(String username);
}
```
```java
package tacos.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.stereotype.Service;

import tacos.domain.User;
import tacos.repository.UserRepository;

@Service
public class UserService implements UserDetailsService {
    
    private UserRepository userRepo;
    
    @Autowired
    public UserService(UserRepository userRepo) {
        this.userRepo = userRepo;
    }

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {

        
        User user = userRepo.findByUsername(username);
        
        if (user != null) return user;
        
        throw new UsernameNotFoundException("User '" + username + "' not found");
    }

}
```
```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Autowired
    UserDetailsService userDetailsService;

    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {

        authenticationManagerBuilder
            .userDetailsService(userDetailsService);

    }
}
```
```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Autowired
    UserDetailsService userDetailsService;

        
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new StandardPasswordEncoder("53cr3t");
    }


    @Override
    protected void configure(AuthenticationManagerBuilder authenticationManagerBuilder) throws Exception {

        authenticationManagerBuilder
            .userDetailsService(userDetailsService)
            .passwordEncoder(passwordEncoder());


    }
}
```

#### Registering Users

```java
package tacos.controllers;

import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import tacos.repository.UserRepository;
import tacos.service.RegistrationService;

@Controller
@RequestMapping("/auth")
public class RegistrationController {
    
    private UserRepository userRepo;
    private PasswordEncoder passwordEncoder;
    
    public RegistrationController(UserRepository userRepo, PasswordEncoder passwordEncoder) {
        this.userRepo = userRepo;
        this.passwordEncoder = passwordEncoder;
    }
    
    @GetMapping
    public String registerForm() {
        return "registration";
    }

    @PostMapping
    public String processRegistration(RegistrationService registrationService) {
        userRepo.save(registrationService.toUser(passwordEncoder));
        return "redirect:/login";
    }
}
```
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
	xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Taco Cloud</title>
</head>

<body>


<h1> Registration </h1>
	<img th:src="@{/images/TacoCloud.jpeg}" />
<form method="POST" th:action="@{/register}" id="registerForm">

	<label for="username"> Usernane: </label>
	<input type="text" name="username">
	<br>
	
		<label for="password"> Password: </label>
	<input type="password" name="password">
	<br>

	<label for="confirm"> Confirm: </label>
	<input type="password" name="confirm">
	<br>
		<label for="fullname"> Full Name: </label>
	<input type="text" name="fullname">
	<br>
	
		<label for="street"> Street: </label>
	<input type="text" name="street">
	<br>
	
		<label for="city"> City: </label>
	<input type="text" name="city">
	<br>
	
		<label for="state"> State: </label>
	<input type="text" name="state">
	<br>
	
		<label for="zip"> Zip: </label>
	<input type="text" name="zip">
	<br>
	
		<label for="phone">Phone: </label>
	<input type="text" name="phone">
	<br>
	
	<input type="submit" value="Register" />
</form>

</body>
</html>
```
```java
package tacos.service;

import org.springframework.security.crypto.password.PasswordEncoder;

import lombok.Data;
import tacos.domain.User;

@Data
public class RegistrationService {

    private String username;
    private String password;
    private String fullname;
    private String street;
    private String city;
    private String state;
    private String zip;
    private String phone;
    
    public User toUser(PasswordEncoder passwordEncoder) {

        return new User(username, passwordEncoder.encode(password), fullname, street, city, state, zip, phone);
    }

}
```

## 4.3 Securing Web Requests

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {
        // ...
    }
}
```
> This `configure()` method accepts an `HttpSecurity` object, which can be used to configure how security is handled at the web level. Among the many things you can configure the `HttpSecurity` are these: 
> - Requiring that certain security conditions be met before allowing a request to be served
> - Configuring a custom login page
> - Enabling users to log out of the application 
> - Configuring cross-site request forgery protection  
> Intercepting requests to ensure that the user has proper authority is one of the most common things you'll configue `HttpSecurity` to do.


### 4.3.1 Securing Requests

> You need to ensure that requests for `/design` and `/orders` are only available to authenticated users; all other requests should be permitted for all users. The following `configure()` implementation does exactly that: 
```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {

            httpSecurity
                .authorizeRequests()
                .antMatchers("/design", "/orders")
                    .hasRole("ROLE_USER")
               .antMatchers("/", "/**").permitAll();

    }
}
```
> The call to `authorizeRequests()` returns an object (`ExpressionInterceptUrlRegistry`) on which you can specify URL paths and patterns and the security requirements for those paths. In this case, you specify two security rules: 
> - Requests for `/design` and `/orders` should be for users with a granted authority of `ROLE_USER`
> - All requests should be permitted to all users.  
> The order of these rules is important. Security rules declared first take precedence over those declared lower down. If you were to swap the order of those two security rules, all requests would have `permitAll()` applied to them; the rule for `/design` and `/orders` requests would have no effect.  

Below are other available methods for declaring security requirements for request paths:  

> | Method  | What it does |
>| ------------- | ------------- |
>| `access(String)`  | Allows access if the given SpEL expression evaluates to `true`  |
>| `anonymous()`  | Allows access to anonymous users  |
>| `authenticated()`  | Allows access to authenticated users  |
>| `denyAll()`  | Denies access unconditionally  |
>| `fullyAuthenticated()`  | Allows access if the user is fully authenticated (not remembered)  |
>| `hasAnyAuthority(String...)`  | Allows access if the user has any of the given authorities  |
>| `hasAnyRole(String...)`  | Allows access if the user has any of the given roles  |
>| `hasAuthority(String)`  | Allows access if the user has the given authority  |
>| `hasIpAddress(String)`  | Allows access if the request comes from the given IP address |
>| `hasRole(String)`  | Allows access if the user has the given role |
>| `not()`  | Negates the effect of any of the other access methods  |
>| `permitAll()`  | Allows access unconditionally  |
>| `rememberMe()`  | Allows access for users who are authenticated via remember-me  |  
>
> Most of the methods [above] provide essential security rules for request handling, but they're self-limiting, only enabling security rules as defined by those methods. Alternatively, you can use the `access()` method to provide a SpEL expression to declare richer security rules. Spring Security extends SpEL to include several security-specific values and functions [...]:  
> 
> | Security Expression  | What it evaluates to |
>| ------------- | ------------- |
>| `authentication`  | The user's authentication object |
>| `denyAll`  | Always evaluates to `false` |
>| `hasAnyRole(list of roles)`  | `true` if the user has any of the given roles |
>| `hasRole(role)`  | `true` if the user has the given role |
>| `hasIpAddress(IP Address)`  | `true` if the request comes from the given IP address |
>| `isAnonymous()`  | `true` if the user is anonymous |
>| `isAuthenticated()`  | `true` if the user is authenticated |
>| `isFullyAuthenticated()`  | `true` if the user is fully authenticated (not authenticated with remember-me) |
>| `isRememberMe()`  | `true` if the user was authenticated via remember-me |
>| `permitAll`  | Always evaluates to `true` |
>| `principal`  | The user's principal object |  
>
> As you can see, most of the security expression extensions [above] correspond to similar methods [from Spring Security].  
> In fact, using `access()` method along with the `hasRole()` and `permitAll` expressions, you can rewrite `configure()` as follows:  
```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {

        httpSecurity
        .authorizeRequests()
            .antMatchers("/design", "/orders")
                .access("hasRole('ROLE_USER')")
            .antMatchers("/", "/**").access("permitAll");
        
    }
}
```

### 4.3.2 Creating a Custom Login Page  

> To replace the built-in login page, you first need to tell Spring Security what path your custom login page will be at. That can be done by calling `formLogin()` on the `HttpSecurity` object passed into `configure()`:  

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {

        httpSecurity
        .authorizeRequests()
            .antMatchers("/design", "/orders")
                .access("hasRole('ROLE_USER')")
            .antMatchers("/", "/**").access("permitAll")
            .and()
            .formLogin()
                .loginPage("/login");
        
    }
}
```

> Notice that before you call `formLogin()`, you bridge this section of configuration and the previous section with a call to `and()`. The `and()` method signifies that you're finished with the authorization configuration and are ready to apply some additional HTTP configuration. You'll use `and()` several times as you begin new sections of configurations.  
> After the bridge, you call `formLogin()` to start configuring your custom login form. The call to `loginPage()` after that designates the path where your custom login page will be provided. When Spring Security determines that the user is unauthenticated and needs to log in, it will redirect them to this path. 
> 
> Now you need to provide a controller that handles requests at that path. Because your login page will be fairly simple [...] it's easy enough to declare it as a view controller in `WebConfig`. The following `addViewController()` method sets up the login page view controller alongside the view controller that maps `"/"` to the home controller:  

```java
package tacos.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addViewController("/").setViewName("home");
        registry.addViewController("/login");
    }

}
```

> Finally, you need to define the login page view itself.

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
	xmlns:th="http://www.thymeleaf.org">
<head>
	<meta charset="UTF-8">
	<title>Taco Cloud</title>
</head>

<body>

<h1>Login</h1>
	<img th:src="@{/images/TacoCloud.jpeg}" />

	<div th:if="${error}">
	Unable to login. Check your username and password
	</div>

	<p>New here? Click <a th:href="@{/auth}">here</a> to register.</p>

	<form method="POST" th:action="@{/login}" id="loginForm">


		<label for="username">Username: </label>
		<input type="text" name="username" id="username"/>
		<br>

		<label for="password">Password: </label>
		<input type="password" name="password" id="password"/>
		<br>

		<input type="submit" value="Login"/>

	</form>

</body>

</html>
```

> The key things to note about this login page are the path it posts to and the names of the username and password fields. By default, Spring Security listens for login requests at `/login` and expects that the username and password fields be names `username` and `password`.  
> This configurable, however. For example, the following configuration customizes the path and field names: 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {

        httpSecurity
        .authorizeRequests()
            .antMatchers("/design", "/orders")
                .access("hasRole('ROLE_USER')")
            .antMatchers("/", "/**").access("permitAll")
            .and()
            .formLogin()
                .loginPage("/login")
                .loginProcessingUrl("/authenticate")
                .usernameParameter("user")
                .passwordParameter("pwd");
        
    }
}
```

> Here, you specify that Spring Security should listen for requests to `/authenticate` to handle login submissions. Also, the username and password fields should now be named `user` and `pwd`. 
> 
> By default, a successful login will take the user directly to the page that they were navigating to when Spring Security determined that they needed to log in. If the user were to directly navigate to the login page, a successful login would take them to the root path (for example, the homepage). But you can change that by specifying a default success page: 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {

        httpSecurity
        .authorizeRequests()
            .antMatchers("/design", "/orders")
                .access("hasRole('ROLE_USER')")
            .antMatchers("/", "/**").access("permitAll")
            .and()
            .formLogin()
                .loginPage("/login")
                .defaultSuccessUrl("/design");
        
    }
}
```

> As configured here, if the user were to successfully log in after directly going to the login page, they would be directed to the `/design` page.  
> Optionally, you can force the user to the design after login, even if they were navigating elsewhere prior to logging in, by passing `true` as a second parameter to `defaultSuccessUrl`:

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {

        httpSecurity
        .authorizeRequests()
            .antMatchers("/design", "/orders")
                .access("hasRole('ROLE_USER')")
            .antMatchers("/", "/**").access("permitAll")
            .and()
            .formLogin()
                .loginPage("/login")
                .defaultSuccessUrl("/design", true);
        
    }
}
```

### 4.3.3 Logging Out

> To enable logout, you simply need to call `logout` on the `HttpSecurity` object: 

```java
@SuppressWarnings("deprecation")
@Configuration
@EnableWebSecurity
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    
    @Override
    protected void configure(HttpSecurity httpSecurity) throws Exception {

        httpSecurity
        .authorizeRequests()
            .antMatchers("/design", "/orders")
                .access("hasRole('ROLE_USER')")
            .antMatchers("/", "/**").access("permitAll")
            .and()
            .formLogin()
                .loginPage("/login")
                .defaultSuccessUrl("/design", true)
            .and()
            .logout()
                .logoutSuccessUrl("/");
        
    }
}
```

> This sets up a security filter that intercepts `POST` requests to `/logout`. Therefore, to provide logout capability, you just need to add a logout form and button to the views in your application: 

```html
<form method="POST" th:action="@{/logout}">
    <input type="submit" value="Logout"/>
</form>
```

> When the user clicks the button, their session will be cleared, and they will be logged out of the application. By default, they'll be redirected to the login page where they can log in again. But if you'd rather they be sent to a different page, you can call `logoutSuccessFilter()` to specify a different post-logout landing page.

### 4.3.4 Preventing Cross-Site Request Forgery 

## 4.4 Knowing Your User

> To achieve the desired connection between an `Order` entity and a `User` entity, you need to add a new property to the `Order` class: 

```java
package tacos.domain;

import java.io.Serializable;
import javax.persistence.Entity;
import javax.persistence.ManyToOne;
import javax.persistence.Table;
import lombok.Data;

@Data
@Entity
@Table(name="Taco_Order")
public class Order implements Serializable{
    
    //...

    @ManyToOne
    private User user;
    
    //...

}
```

> The `@ManyToOne` annotation on this property indicates that an order belongs to a single user, and conversely, that a user may have many orders.  

> In `OrderController`, the `processOrder()` method is responsible for saving an order. It will need to be modified to determine who the authenticated user is and to call `setUser()` on the `Order` object to connect the order with the user.  
> There are several ways to determine who the user is. These are a few of the most common ways: 
> - Inject a `Principal` object into the controller method
> - Inject a `Authentication` object into the controller method
> - Use `SecurityContextHolder` to get at the security context
> - Use an `@AuthenticationPrincipal` annotated method  
> 
> [...]
> 
> Perhaps the cleanest solution of all, however, is to simple accept a `User` object in `processOrder()`, but annotate it with `@AuthenticationPrincipal` so that it will be the authentication's principal: 

```java
package tacos.controllers;

import javax.validation.Valid;

//import org.springframework.security.web.bind.annotation.AuthenticationPrincipal;
import org.springframework.security.core.annotation.AuthenticationPrincipal;
import org.springframework.stereotype.Controller;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.SessionAttributes;
import org.springframework.web.bind.support.SessionStatus;

import lombok.extern.slf4j.Slf4j;
import tacos.domain.Order;
import tacos.domain.User;
import tacos.repository.OrderRepository;

@Slf4j
@Controller
@RequestMapping("/orders")
@SessionAttributes("order")
public class OrderController {
    
    private OrderRepository orderRepo;

    // ...
    
    @PostMapping
    public String processOrder(
            @Valid Order order, 
            @AuthenticationPrincipal User user, 
            SessionStatus sessionStatus, 
            Errors error) 
    {
        
        if(error.hasErrors()) return "orderForm";
        
        order.setUser(user);
        
        orderRepo.save(order);

        sessionStatus.setComplete();
        
        return "redirect:/";
    }
}
```

> What's nice about `@AuthenticationPrincipal` is that it doesn't require a cast (as with `Authentication`), and it limits the security-specific code to the annotation itself. By the time you get the `User` object in `processOrder()`, it's ready to be used and assigned to the `Order`. 