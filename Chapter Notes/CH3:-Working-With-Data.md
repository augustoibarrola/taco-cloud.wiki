# Working with Data 

> In this chapter, you're going to add data persistence to the Taco Cloud application. You'll start by using Spring support for JDBC (Java Database Connectivity) to eliminate boilerplate code. Then you'll rework the data repositories to work with the JPA (Java Persistence API), eliminating even more code. 

## 3.1 Reading and Writing Data with JDBC

> Spring JDBC support is rooted in the `JdbcTemplate` class. `JdbcTemplate` provides a means by which developers can perform SQL operations against a relational database without all the ceremony and boilerplate typically required when working with JDBC. 

### 3.1.2 Working with JdbcTemplate

```xml
<!-- For JDBCTemplate and embedded H2 database -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jdbc</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

#### Defining JDBC Repositories


```java
package tacos.repository;

import tacos.domain.Ingredient;

public interface IngredientRepository {
    
    Iterable<Ingredient> findAll();
    
    Ingredient findOne(String id);
    
    Ingredient save(Ingredient ingredient);

}
```
```java
package tacos.repository;

import java.sql.ResultSet;
import java.sql.SQLException;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.RowMapper;
import org.springframework.stereotype.Repository;

import tacos.domain.Ingredient;

@Repository
public class JDBCIngredientRepository implements IngredientRepository {
    
    private JdbcTemplate jdbc;
    
    @Autowired
    public JDBCIngredientRepository(JdbcTemplate jdbc) {
        this.jdbc = jdbc;
    }

    @Override
    public Iterable<Ingredient> findAll() {
        
        return jdbc.query("select id, name, type from Ingredient", 
                this::mapRowToIngredient);
        
    }

    @Override
    public Ingredient findOne(String id) {

        return jdbc.queryForObject("select id, name, type from Ingredient where id=?", this::mapRowToIngredient, id);
    }

    @Override
    public Ingredient save(Ingredient ingredient) {
        
        jdbc.update(
                "insert into Ingredient (id, name type) values (?, ?, ?)", 
                ingredient.getId(), 
                ingredient.getName(), 
                ingredient.getType().toString());
       
        return ingredient;
    }

    private Ingredient mapRowToIngredient(ResultSet resultset, int rowNumber) throws SQLException {
        
        
        return new Ingredient(resultset.getString("id"), resultset.getString("name"), Ingredient.Type.valueOf(resultset.getString("type")));
    }

}
```

> By annotating `JDBCIngredientRepository` with `@Repository`, you declare that it should be automatically discovered by Spring component scanning and instantiated as a bean in the Spring application context.  
> When Spring creates the `JDBCIngredientRepository` bean, it injects it with `JdbcTemplate` via the `@Autowired` annotated construction. The cunstructor assigns the `JdbcTemplate` to an instance variable that will be used in other methods to query and insert into the database. 

<br>

> With `JdbcIngredientRepository` complete, you can now inject it into `DesignTacoController` and use it to provide a list of `Ingredient` objects instead of using hardcoded values: 

```java 
package tacos.controllers;

import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

import javax.validation.Valid;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import lombok.extern.slf4j.Slf4j;
import tacos.domain.Ingredient;
import tacos.domain.Taco;
import tacos.domain.Ingredient.Type;
import tacos.repository.IngredientRepository;

@Slf4j
@Controller
@RequestMapping("/design")
public class DesignTacoController {
    
    private final IngredientRepository ingredientRepo;
    
    @Autowired
    public DesignTacoController(IngredientRepository ingredientRepo) {
        this.ingredientRepo = ingredientRepo;
    };

    @GetMapping
    public String showDesignForm(Model model) {
        
        List<Ingredient> ingredients = new ArrayList<>();
        
        ingredientRepo.findAll().forEach(i -> ingredients.add(i));
        
        Type[] types = Ingredient.Type.values();
        
        for (Type type : types) {
            
            model.addAttribute(type.toString().toLowerCase(),
                    filterByType(ingredients, type));
        }
        
        model.addAttribute("design", new Taco());
        return "design";
    }
    
    @PostMapping
    public String processDesign(@Valid Taco design, Errors errors) {
        
        if(errors.hasErrors()) return "design";
        
        log.info("Processing design: " + design);
        
        return "redirect:orders/current";
    }

    private List<Ingredient> filterByType(List<Ingredient> ingredients, Type type) {
        return ingredients
                .stream()
                .filter(x -> x.getType().equals(type))
                .collect(Collectors.toList());
    }

}
```

### 3.1.3 Defining a Scheme and Preloading Data


> Aside from the `Ingredient` table, you're also going to need some tables that hold order and design information.   
> 
> [...]  
> 
> The big question is where to put this schema definition. As it turns out, Spring Boot answers that question.  
> If there's a file named `schema.sql` in the root of the application's classpath, then the SQL in that file wiull be executed against the database when the application starts.  
> Therefore, you should place [the SQL file] in your project as a file named `schema.sql` in the `src/main/resources` folder. 

```SQL
create table if not exists Ingredient (
	id varchar(10) not null,
	name varchar(25) not null, 
	INGREDIENT_TYPE ENUM('WRAP', 'PROTEIN', 'VEGGIES', 'CHEESE', 'SAUCE') NOT NULL	
);

create table if not exists Taco (
	id identity,
	name varchar(50) not null, 
	createdAt timestamp not null
);

create table if not exists Taco_Ingredients (
	taco bigint not null, 
	ingredient varchar(4) not null
);

alter table Ingredient 
	add constraint Ingredient_PK primary key (id); 

alter table Taco_Ingredients
	add foreign key (taco) references Taco(id);
	
alter table Taco_Ingredients
	add foreign key (ingredient) references Ingredient(id);
	
create table if not exists Taco_Order (
	id identity, 
	deliveryName varchar(50) not null, 
	deliveryStreet varchar(50) not null, 
	deliveryCity varchar(50) not null, 
	deliveryState varchar(2) not null, 
	deliveryZip varchar(10) not null, 
	ccNumber varchar(16) not null, 
	ccExpiration varchar(5) not null, 
	ccCVV varchar(3) not null, 
	placedAt timestamp not null
);

create table if not exists Taco_Order_Tacos (
	tacoOrder bigint not null, 
	taco bigint not null
);

alter table Taco_Order_Tacos
	add foreign key (tacoOrder) references Taco_Order(id);
alter table Taco_Order_Tacos
	add foreign key (taco) references Taco(id);
```

<br>

> You also need to preload the database with some ingredient data. Fortunately, Spring Boot will also execute a file named `data.sql` from the root of the classpath when the application starts.   
> Therefore, you can load the database with ingredient data using the insert statements [in the `data.sql` file] placed in the `src/main/resources/data.sql`

```SQL
delete from Taco_Order_Tacos;
delete from Taco_Ingredients;
delete from Taco;
delete from Taco_Order;

delete from Ingredient; 

insert into Ingredient(id, name, INGREDIENT_TYPE )
	values ('FLTO', 'Flour Tortilla', 'WRAP' );
	
insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('COTO','Corn Tortilla', 'WRAP');

insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('GRBF', 'Ground Beef', 'PROTEIN');

insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('CARN', 'Carnitas', 'PROTEIN');

insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('TMTO', 'Diced Tomatoes', 'VEGGIES');
	
insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('LETC', 'Lettuce', 'VEGGIES');
	
insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('CHED', 'Cheddar', 'CHEESE');
	
insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('JACK', 'Monterrey Jack', 'CHEESE');
	
insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('SLSA', 'Salsa', 'SAUCE');

insert into Ingredient(id, name, INGREDIENT_TYPE )
	values('SRCR', 'Sour Cream', 'SAUCE');
```

### 3.1.4 Inserting Data

> Two ways to save data with `JdbcTemplate` include the following: 
> - Directly, using the `update()` method
> - Using the `SimpleJdbcInsert` wrapper class. 

#### Saving Data With JdbcTemplate

```java
package tacos.repository;

import tacos.domain.Taco;

public interface TacoRepository {

    Taco save(Taco taco);
}
```
```java
package tacos.repository;

import tacos.domain.Order;

public interface OrderRepository {
    
    Order save(Order order);

}
```
```java
package tacos.repository;

import java.sql.Timestamp;
import java.sql.Types;
import java.util.Arrays;
import java.util.Date;

import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Repository;
import org.springframework.jdbc.core.PreparedStatementCreator;
import org.springframework.jdbc.core.PreparedStatementCreatorFactory;
import org.springframework.jdbc.support.GeneratedKeyHolder;
import org.springframework.jdbc.support.KeyHolder;

import tacos.domain.Ingredient;
import tacos.domain.Taco;

@Repository
public class JDBCTacoRepository implements TacoRepository {
    
    private JdbcTemplate jdbc;
    
    public JDBCTacoRepository(JdbcTemplate jdbc) {this.jdbc = jdbc;};
    
    @Override
    public Taco save(Taco taco) {

        long tacoId = saveTacoInfo(taco);
        
        taco.setId(tacoId);
        
        for(Ingredient ingredient : taco.getIngredients()) {
            saveIngredientToTaco(ingredient, tacoId);
        }
        
        return taco;
    }

    private long saveTacoInfo(Taco taco) {

        taco.setCreatedAt(new Date());
        
        PreparedStatementCreator preparedStatementCreator = 
                new PreparedStatementCreatorFactory(
                        "insert into Taco (name, createdAt) values (?, ?)", 
                        Types.VARCHAR, 
                        Types.TIMESTAMP
                        ).newPreparedStatementCreator(
                                Arrays.asList(
                                        taco.getName(),
                                        new Timestamp(taco.getCreatedAt().getTime()))
                                );

        KeyHolder keyHolder = new GeneratedKeyHolder();
        
        jdbc.update(preparedStatementCreator, keyHolder);
        
        return keyHolder.getKey().longValue();
    }

    private void saveIngredientToTaco(Ingredient ingredient, long tacoId) {

        jdbc.update(
                "insert into Taco_Ingredients (taco, ingredient)" + 
                "values (?, ?)",
                tacoId, ingredient.getId());
    }

}
```
> As you can see the `save()` method starts by calling the `private` `saveTacoInfo()` method, and then uses the taco ID returned from that method to call `saveIngredientToTaco()`, which saves each ingredient. 
> 
> [ ... ]
> 
> When you insert a row into `Taco`, you need to know the ID generated by the database so that you can reference it in each of the ingredients. The `update()` method, used when saving ingredient data, doesn't help you get at the generated ID, so you need a different `update()` method here.  
> The `update()` method you need accepts a `PreparedStatementCreator` and a `KeyHolder`. It's the `KeyHolder` that will provide the generated taco ID. But in order to use it, you must also create a `PreparedStatementCreator`.   
> [ ... ]  
> Start by creating a `PreparedStatementCreatorFactory`, giving it the SQL you want to execute, as well as the types of each query parameter. Then call `newPreparedStatementCreator()` on that factory, passing in the values needed in the query parameters to produce the `PreparedStatementCreator`.  
> With a `PreparedStatementCreator` in hand, you can call `update()`, passing in `PreparedStatementCreator` and `KeyHolder` (in this case, a `GeneratedKeyHolder` instance). Once the `update()` is finished, you can return the taco ID by returning `keyHolder.getKey().longValue()`.  
> Back in `save()`, cycle through each `Ingredient` in `Taco`, calling `saveIngredientToTaco()`. The `saveIngredientToTaco()` method uses the simpler form of `update()` to save ingredient references to the `Taco_Ingredients` table. 
>

<br>

> All that's left to do with `TacoRepository` is to inject it into the `DesignTacoController` and use it when saving tacos. 

```java
package tacos.controllers;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.SessionAttributes;

import lombok.extern.slf4j.Slf4j;
import tacos.repository.IngredientRepository;
import tacos.repository.TacoRepository;

@Slf4j
@Controller
@RequestMapping("/design")
@SessionAttributes("order")
public class DesignTacoController {
    
    private final IngredientRepository ingredientRepo;
    
    private TacoRepository tacoRepo;
    
    @Autowired
    public DesignTacoController(IngredientRepository ingredientRepo, TacoRepository tacoRepo) {
        this.ingredientRepo = ingredientRepo;
        this.tacoRepo = tacoRepo;
    };

}
```
> [...] the constructor takes both an `IngredientRepository` and a `TacoRepository`. It assigns both to instance variables so that they can be used in the `showDesignForm()` and `processDesign()` methods.  
> Speaking of the `processDesign()` method, its changes are a bit more extensive than the changes you made to `showDesignForm()`.

```java
@Slf4j
@Controller
@RequestMapping("/design")
@SessionAttributes("order")
public class DesignTacoController {
    
    @ModelAttribute(name = "order")
    public Order order() {
        return new Order();
    }
    
    @ModelAttribute(name = "taco")
    public Taco taco() {
        return new Taco();
    }
    
    @PostMapping
    public String processDesign(@Valid Taco design, @ModelAttribute Order order, Errors errors) {
        
        if(errors.hasErrors()) return "design";
        
        Taco savedTaco = tacoRepo.save(design);
        order.addTaco(savedTaco);
        
        return "redirect:orders/current";

    }

}
```

> [...] `DesignTacoController` is not annotated with `@SessionAttributes("order")` and that it has a new `@ModelAttribute` annotated method, `order()`. As with `taco()` method, the `@ModelAttribute` annotation on `order()` ensures that an `Order` object will be created in the model. But unlike the `Taco` object in the session, you need the order to be present across multiple requests so that you can create multiple tacos and add them to the order. The class-level `@SessionAttributes` annotation specifies any model objects like the order attribute that should be kept in session and available across multiple requests.  
> The real processing of a taco design happens in the `processDesign()` method, which no accepts an `Order` object as a parameter, in addition to `Taco` and `Errors` objects. The `Order` parameter is annotated with `@ModelAttribute` to indicate that its value should come from the model and that Spring MVC shouldn't attempt to bind request parameters to it.  
> After checking for validation errors, `processDesign()` uses the injected `TacoRepository` to save the taco. It then adds the `Taco` object to the `Order` that's kept in the session.  
> In fact, the `Order` object remains in the session and isn't saved to the database until the user completes and submits the order form. At that point, `OrderController` needs to call out to an implementation of `OrderRepository` to save the order.

#### Inserting Data with SimpleJdbcInsert

> When it comes to saving orders, [...] You must not only save the order data to the `Taco_Order` table, but also references to each taco in the order to the `Taco_Order_Tacos` table. But rather than use the cumbersome `PreparedStatementCreator`, [we can use] `SimpleJdbcInsert`, an object that wraps `JdbcTemplate` to make it easier to insert data into a table.  
> You'll start by creating `JdbcOrderRepository`, and implementation of `OrderRepository`.

```java
package tacos.repository;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.core.simple.SimpleJdbcInsert;
import org.springframework.stereotype.Repository;

import com.fasterxml.jackson.databind.ObjectMapper;

import tacos.domain.Order;

@Repository
public class JDBCOrderRepository implements OrderRepository {
    
    private SimpleJdbcInsert orderInserter;
    private SimpleJdbcInsert orderTacoInserter;
    private ObjectMapper objectMapper;
    
    
    @Autowired 
    public JDBCOrderRepository(JdbcTemplate jdbc) {
        this.orderInserter = new SimpleJdbcInsert(jdbc)
                .withTableName("Taco_Order")
                .usingGeneratedKeyColumns("id");
        
        this.orderTacoInserter = new SimpleJdbcInsert(jdbc)
                .withTableName("Taco_Order_Tacos");
        
        this.objectMapper = new ObjectMapper();
    }
}
```
> Like `JdbcTacoRepository`, `JdbcOrderRepository` is injected with `JdbcTemplate` through its constructor. But instead of assigning `JdbcTemplate` directly to an instance variable, the constructor uses it to construct a couple of `SimpleJdbcInsert` instances.  
> 
> The first instance, which is assigned to the `orderInserter` instance variable, is configured to work with the `Taco_Order` table and to assume that the id property will be provided or generated by the database.  
> 
> The second instance, assigned to `orderTacoInserter`, is configured to work with the `Taco_Order_Tacos` table but makes no claims about how any IDs will be ghenerated in that table.  
> 
> The constructor also created an instance of Jackson's `ObjectMapper` and assigns it to an instance variable. 

```java
    @Override
    public Order save(Order order) {
        order.setPlacedAt(new Date());
        
        long orderId = saveOrderDetails(order);
        
        order.setId(orderId);
        
        List<Taco> tacos = order.getTacos();
        
        for(Taco taco: tacos) {
            saveTacoToOrder(taco, orderId);
        }
        
        return order;
        
    }
    
    private long saveOrderDetails(Order order) {
        
        @SuppressWarnings("unchecked")
        Map<String, Object> values = objectMapper.convertValue(order, Map.class);
        
        values.put("placedAt", order.getPlacedAt());
        
        long orderId = orderInserter.executeAndReturnKey(values).longValue();
        
        return orderId;
    }
    
    private void saveTacoToOrder(Taco taco, long orderId) {
        Map<String, Object> values = new HashMap<>();
        
        values.put("tacoOrder", orderId);
        values.put("taco", taco.getId());
        orderTacoInserter.execute(values);
    }
```
>`SimpleJdbcInsert` has a couple of useful methods for executing the insert: `execute()` and `executeAndReturnKey()`. Both accept a `Map<String, Object>`, where the map keys correspond to the column names in the table the data is inserted into. The map values are inserted into those columns. 

<br>

> Now you can inject `OrderRepository` into `OrderController` and start using it.
```java
package tacos.controllers;

import javax.validation.Valid;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.SessionAttributes;
import org.springframework.web.bind.support.SessionStatus;

import lombok.extern.slf4j.Slf4j;
import tacos.domain.Order;
import tacos.repository.OrderRepository;

@Slf4j
@Controller
@RequestMapping("/orders")
@SessionAttributes("order")
public class OrderController {
    
    private OrderRepository orderRepo;
    
    public OrderController(OrderRepository orderRepo) {this.orderRepo = orderRepo;}
    
    @GetMapping("/current")
    public String orderForm(Model model) {return "orderForm";}
    
    @PostMapping
    public String processOrder(@Valid Order order, SessionStatus sessionStatus, Errors error) {
        
        if(error.hasErrors()) return "orderForm";
        
        orderRepo.save(order);

        sessionStatus.setComplete();
        
        return "redirect:/";
    }
}
```

> Here [in `processOrder()`], the `Order` object submitted in the form (which also happens to be the same `Order` object maintained in session) is saved via the `save()` method on the injected `OrderRepository`.  
> Once the order is saved, you don't need it hanging around in a session anymore. In fact, if you don't clean it out, the order remains in session, including its associated tacos, and the next order will start with whatever tacos the old order contained. Therefore, the `processOrder()` method asks for a `SessionStatus` parameter and calls its `setComplete()` method to reset the session.

<br>

> You might also find it helpful to dig around in the database. Because you're using H2 as your embedded database, and because you have Spring Boot DevTools in place, you should be able to point your browser to `http://localhost:8080/h2-console` to see the H2 Console. The default credentials should get you in, although you'll need to be sure that the JDBC URL diels is set to `jdbc:h2:mem:testdb`. Once logged in, you should be able to issue any query you like against the tables in the Taco Cloud schema.

NOTE: Add the following configurations to `application.properties` to ensure H2 Console connectivity <sup>[1](#fn1)</sup>:

```
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=sa
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true
spring.jpa.hibernate.ddl-auto=none
spring.sql.init.mode=always
```

![h2 console](../Images/h2-console.png)

## 3.2 Persisting Data with Spring Data JPA

> Spring Data JPA is available to Spring Boot applications with the JPA Starter. This starter dependency not only brings in Spring Data JPA, but also transitively includes Hibernate as the JPA implementation: 

```xml
		<!-- For Spring Data JPA -->
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-jpa</artifactId>
		</dependency>
```

### 3.2.2 Annotating the Domain as Entities

> [...] Spring Data does some amazing things when it comes to creating repositores. But unfortunately, it doesn't help much when it comes to annotating your domain objects with JPA mapping annotations. You'll need to open up `Ingredient`, `Taco`, and `Order` classes and throw in a few annotations. 

```java
package tacos.domain;

import lombok.Data;

import javax.persistence.Entity;
import javax.persistence.Id;

import lombok.AccessLevel;
import lombok.NoArgsConstructor;
import lombok.RequiredArgsConstructor;

@Data
@RequiredArgsConstructor
@NoArgsConstructor(access=AccessLevel.PRIVATE, force=true)
@Entity
public class Ingredient {
	
    @Id
	private final String id;
	private final String name;
	private final Type type;
    
	public static enum Type {
		
		WRAP, PROTEIN, VEGGIES, CHEESE, SAUCE
		
	}

}
```

> In order to declare this as a JPA entity, `Ingredient` must be annotated with `@Entity`. And its `id` property must be annotated with `@Id` to designate it as the property that will uniquely identify the entity in the database.  
> In addition to the JPA-specific annotations, you'll also note that you've added a `@NoArgsConstructor` annotation at the class level. JPA required that entities have a no-arguments constructor, so Lombok's `@NoArgsConstructor` does that for you. you don't want to be able to use it, though, so you make it `private` by setting the access attribute to `AccessLevel.PRIVATE`. And because there are `final` properties that must be set, you also set the `force` attribute to `true`, which results in the Lombok-generated constructor setting them to `null`.  
> You also add a `@RequiredArgsConstructor`. The `@Data` implicitly adds a required arguments constructor, but when a `@NoArgsConstructor` is used, that constructor gets removed. An explicit `@RequiredArgsConstructor` ensures that you'll still have a required arghuments constructor in addition to the `private` no-arguments constructor.

<br>

```java
package tacos.domain;

import java.util.Date;
import java.util.List;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.ManyToMany;
import javax.persistence.PrePersist;
import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;

import lombok.Data;

@Data
@Entity
public class Taco {
    
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;
    
    private Date createdAt;
    
    @NotNull
    @Size(min=5, message="Name must be at least 4 characters long")
    private String name;
    
    @ManyToMany(targetEntity=Ingredient.class)
    @Size(min=1, message="You must choose at least 1 ingredient")
    private List<Ingredient> ingredients;
    
    @PrePersist
    void createdAt() {
        this.createdAt = new Date();
    }

}
```
> [...] `Taco` class is now annotated with `@Entity` and has its `id` property annotated with `@Id`. Because you're relying on the database to automatically generate the ID value, you also annotate the `id` property with `@Generatedvalue`, specifying a `strategy` of `AUTO`.  
> To declare the rleationship between a `Taco` and its associated `Ingredient` list, you annotate `ingredients` with `@ManyToMany`. A `Taco` can have many `Ingredient` objects, and an `Ingredient` can be a part of many `Tacos`.  
> [The] new method, `createdAt()`, which is annotated with `@PrePersist`. You'll use this to set the `createdAt` property to the current date and time before `Taco` is persisted. 

<br>

```java
package tacos.domain;

import java.io.Serializable;
import java.util.ArrayList;
import java.util.Date;
import java.util.List;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.ManyToMany;
import javax.persistence.PrePersist;
import javax.persistence.Table;
import javax.validation.constraints.Digits;
import javax.validation.constraints.NotBlank;
import javax.validation.constraints.Pattern;

import org.hibernate.validator.constraints.CreditCardNumber;

import lombok.Data;

@Data
@Entity
@Table(name="Taco_Order")
public class Order implements Serializable{
    
    private static final long serialVersionUID = 1L;
    
    @Id
    @GeneratedValue(strategy=GenerationType.AUTO)
    private Long id;
    private Date placedAt;
    @NotBlank(message="Name is required")
    private String name;
    @NotBlank(message="Street is required")
    private String street;
    @NotBlank(message="City is required")
    private String city;
    @NotBlank(message="State is required")
    private String state;
    @NotBlank(message="Zip Code is required")
    private String zip;
    @CreditCardNumber(message="Not a valid credit card number")
    private String ccNumber;
    @Pattern(regexp="^(0[1-9]|1[0-2])([\\/])([1-9][0-9])$", message="Must be formatted MM/YY")
    private String ccExpiration;
    @Digits(integer=3, fraction=0, message="Invalid CVV")
    private String ccCVV;
    @ManyToMany(targetEntity=Taco.class)
    private List<Taco> tacos = new ArrayList<>();
    
    public void addTaco(Taco taco) {this.tacos.add(taco);}
    
    @PrePersist
    void placedAt() {this.placedAt = new Date();}

}
```
> [...] There's one new annotation at the class level: `@Table`. This specifies that `Order` entities should be persisted to a table named `Taco_Order` in the database.  
> Although you could have used this annotation on any of the entities, it's necessary with `Order`. Without it, JPA would default to persisting the entities to a table named `Order`, but _Order_ is a reserved word in SQL and would cause problems.

### 3.2.3 Declaring JPA Repositories

> In the JDBC versions of the repositories, you explicitly declared the methods you wanted the repository to provide. But with Spring Data, you can extend the `CrudRepository` interface instead.  
> `CrudRepository` declares about a dozen methods for CRUD (create, read, update, delete) operations. Notice that it is parameterized, with the first parameter being the entity type the repository is to persist, and the second parameter being the type of the entity ID property.  
> [With] Spring Data JPA – there's no need to write an implementation! When the application starts, Spring Data JPA automatically generates an implementation on the fly. This means the repositories are ready to use from the get-go.

```java
package tacos.repository;

import org.springframework.data.repository.CrudRepository;

import tacos.domain.Ingredient;
import tacos.domain.Taco;

public interface IngredientRepository extends CrudRepository<Ingredient, Long> {}
```
```java
package tacos.repository;

import org.springframework.data.repository.CrudRepository;

import tacos.domain.Taco;

public interface TacoRepository extends CrudRepository<Taco, Long> {}
```
```java
package tacos.repository;

import org.springframework.data.repository.CrudRepository;

import tacos.domain.Order;

public interface OrderRepository extends CrudRepository<Order, Long> {}
```

<br>

---

<a name="fn1">[1]</a>: Many thanks to [this article from Folks Talk](https://www.folkstalk.com/2022/09/database-memtestdb-not-found-either-pre-create-it-or-allow-remote-database-creation-not-recommended-in-secure-environments-90149-200-90149-90149-help-with-code-examples.html) for helping me figure out how to access the H2 Console, as well as [this article from Baeldung](https://www.baeldung.com/jpa-persisting-enums-in-jpa) for helping me figure out proper JPA annotations for `enum` types and finally [this article from java2s](http://www.java2s.com/Code/SQL/Data-Type/UsetwoENUMdatatypeinatable.htm) for how to properly declare an `enum` column in the H2 embedded database. 
