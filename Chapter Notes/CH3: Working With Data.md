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
	id varchar(4) not null,
	name varchar(25) not null, 
	type varchar(10) not null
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

insert into Ingredient(id, name, type)
	values ('FLTO', 'Flour Tortilla', 'WRAP' );
	
insert into Ingredient(id, name, type)
	values('COTO','Corn Tortilla', 'WRAP');

insert into Ingredient(id, name, type)
	values('GRBF', 'Ground Beef', 'PROTEIN');

insert into Ingredient(id, name, type)
	values('CARN', 'Carnitas', 'PROTEIN');

insert into Ingredient(id, name, type)
	values('TMTO', 'Diced Tomatoes', 'VEGGIES');
	
insert into Ingredient(id, name, type)
	values('LETC', 'Lettuce', 'VEGGIES');
	
insert into Ingredient(id, name, type)
	values('CHED', 'Cheddar', 'CHEESE');
	
insert into Ingredient(id, name, type)
	values('JACK', 'Monterrey Jack', 'CHEESE');
	
insert into Ingredient(id, name, type)
	values('SLSA', 'Salsa', 'SAUCE');

insert into Ingredient(id, name, type)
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