# Developing Web Applications

### 2.1.2 Creating a Controller Class 

```java
package tacos;

import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import lombok.extern.slf4j.Slf4j;

import tacos.Ingredient.Type;

@Slf4j
@Controller
@RequestMapping("/design")
public class DesignTacoController {

    @GetMapping
    public String showDesignForm(Model model) {
        List<Ingredient> ingredients = Arrays.asList(
                new Ingredient("FLTO", "Flour Tortilla", Type.WRAP),
                new Ingredient("COTO", "Corn Tortilla", Type.WRAP),
                new Ingredient("GRBF", "Ground Beef", Type.PROTEIN),
                new Ingredient("CARN", "Carnitas", Type.PROTEIN),
                new Ingredient("TMTO", "Diced Tomatoes", Type.VEGGIES),
                new Ingredient("LETC", "Lettuce", Type.VEGGIES),
                new Ingredient("CHED", "Cheddar", Type.CHEESE),
                new Ingredient("JACK", "Monterrey Jack", Type.CHEESE),
                new Ingredient("SLSA", "Salsa", Type.SAUCE),
                new Ingredient("SRCR", "Sour Cream", Type.SAUCE));

        Type[] types = Ingredient.Type.values();
        for (Type type : types) {
            model.addAttribute(type.toString().toLowerCase(),
                    filterByType(ingredients, type));
        }
        model.addAttribute("design", new Taco());
        return "design";
    }

    private List<Ingredient> filterByType(
            List<Ingredient> ingredients, Type type) {
        return ingredients
                .stream()
                .filter(x -> x.getType().equals(type))
                .collect(Collectors.toList());
    }

}
```
| | | |
| ---- | ---- | ---- |
| `@Slf4j` | Lombok-provided annotation that, at runtime, will automatically generate an SLF4J `Logger` in the class. <br><br> Analogous to explicitly adding the following lines of code within the class: <br> `private static final org.slf4j.Logger log = org.slf4j.LoggerFactory.getLogger(DesignTacoController.class);`| |
|`@Controller`| Serves to identity the annotated class as a controller and to mark it as a candidate for component scanning so that Spring will discover it and automatically create an instance of the class as a bean in the Spring Application Context. | |
| `@RequestMapping` | When applied at the class level, this annotation specifies the kind of requests that this controller handles. In this case, it specifies that the `DesignTacoController` will handle requests whose path begins with `/design`|


#### Designing the View

In order to use Thymeleaf, the following dependency needs to be added to the project build. 

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

At runtime, Spring Boot autoconfiguration will see that Thymeleaf is in the classpath and will automatically create the beans that support Thymeleaf viws for Spring MVC. 

### 2.2 Processing Form Submission 

> If you take another look at the `<form>` tag in your view, you can see that its method attribute is set to `POST`. Moreover, the `<form>` doesn't declare an `action` attribute.  
> 
> This means that when the form is submitted, the browser will gather up all the data in the form and sent it to the server in an `HTTP POST` request to the same path for which a `GET` request displayed the form – the `/design` path. 

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
	xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Taco Cloud</title>
</head>

<body>
	<h1>Design Your Taco</h1>
	<img th:src="@{/images/TacoCloud.jpeg}" />

	<form method="POST" th:object="${design}">
		<div class="grid">
			<div class="ingredient-group" id="wraps">
				<h3>Design Your Wrap:</h3>
				<div th:each="ingredient : ${wrap}">
					<input name="ingredients" type="checkbox" th:value="${ingredient.getId()}" /> 
					<span th:text="${ingredient.getName()}">INGREDIENT</span> 
					<br>
				</div>
			</div>
			<div class="ingredient-group" id="proteins">
				<h3>Pick Your Protein:</h3>
				<div th:each="ingredient : ${protein}">
					<input name="ingredients" type="checkbox" th:value="${ingredient.id}" /> 
					<span th:text="${ingredient.getName()}">INGREDIENT</span> 
					<br>
				</div>
			</div>
			<div class="ingredient-group" id="cheeses">
				<h3>Pick Your Cheese:</h3>
				<div th:each="ingredient : ${cheese}">
					<input name="ingredients" type="checkbox" th:value="${ingredient.id}" /> 
					<span th:text="${ingredient.getName()}">INGREDIENT</span> 
					<br>
				</div>
			</div>
			<div class="ingredient-group" id="veggies">
				<h3>Pick Your Veggies:</h3>
				<div th:each="ingredient : ${veggies}">
					<input name="ingredients" type="checkbox" th:value="${ingredient.id}" /> 
					<span th:text="${ingredient.getName()}">INGREDIENT</span> 
					<br>
				</div>
			</div>
			<div class="ingredient-group" id="sauces">
				<h3>Pick Your Sauces:</h3>
				<div th:each="ingredient : ${sauce}">
					<input name="ingredients" type="checkbox" th:value="${ingredient.id}" /> 
					<span th:text="${ingredient.getName()}">INGREDIENT</span> 
					<br>
				</div>
			</div>
		</div>
		<div>
			<h3>Name Your Taco Creation:</h3>
			
			<input type="text" th:field="*{name}" /> <br>
			
			<button>Submit Your Taco</button>
		</div>
	</form>
</body>

</html>
```

<br>

> Therefore, you need a controller handler method on the receiving end of that `POST` request [...] in `DesignTacoController` that handles a `POST` request for `/design`. 

```java
package tacos;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import lombok.extern.slf4j.Slf4j;

@Slf4j
@Controller
@RequestMapping("/design")
public class DesignTacoController {

    @PostMapping
    public String processDesign(Taco design) {
        log.info("Processing design: " + design);
        
        return "redirect:orders/current";
    }
}
```
<br>

> When the form is submitted, the fields in the form are bound to properties of a `Taco` object that's passed as a parameter into `processDesign()`. From there, the `processDesign()` method can do whatever it wants with the `Taco` object. 

```java
package tacos;

import java.util.List;

import lombok.Data;

@Data
public class Taco 
    
    private String name;
    private List<String> ingredients;

}
```
> [...] `Taco` is a straightforward Java domain object with [...] `@Data` to automatically generate essential JavaBean methods for us at compile time so they will be available at runtime. 
>
> If you look back at the form, you'll see several `checkbox` elements, all with the name `ingredients`, and a text input element named `name`. Those fields in the form correspond directly to the `ingredients` and `name` properties of the `Taco` class.  
> 
> The `Name` field on the form only needs to capture a simple textual value. Thus the `name` property of `Taco` is of type `String`.  
> The ingredients check boxes also have textual values, but because zero or many of them may be selected, the `ingredients` property that they're bound to is a `List<String>` that will capture each of the chosen ingredients. 

<br>

> [...] `processDesign()` finishes by returning a `String` value [...] prefixed with `"redirect:"`, indicating that this is a redirect view.  
> More specifically, it indicates that after `processDesign()` completes, the user's browser should be redirected to the relative path `/orders/current`.

```java
package tacos;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import lombok.extern.slf4j.Slf4j;

@Slf4j
@Controller
@RequestMapping("/orders")
public class OrderController {
    
    @GetMapping("/current")
    public String orderForm(Model model) {
        model.addAttribute("order", new Order());
        return "orderForm";
    }
}
```

<br>

> [...] Notice that the `<form>` tag here [...] specifies a form action. Without an action specified, the form would submit an `HTTP POST` request back to the same `URL` that presented the form.  
> But here, you specify that the form should be `POST`ed to `/orders` (using Thymeleaf's `@{...}` operator for a context-relative path).
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
	xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Taco Cloud</title>
</head>

<body>


	<form method="POST" th:action="@{/orders}" th:object="${order}">

		<h1>Order Your Taco Creations!</h1>

		<img th:src="@{/images/TacoCloud.jpeg}" /> <a th:href="@{/design}"
			id="another"> Design Another Taco</a> <br>


		<div th:if="${#fields.hasErrors()}">
			<span class="validationError">Please correct the problems below and resubmit</span>
		</div>

		<h3>Deliver my taco masterpieces to ...</h3>
		
		<label for="name">Name: </label> <input type="text" th:field="*{name}" />
		<br> 
		
		<label for="street"> Street Address: </label> 
		<input type="text" th:field="*{street}" /> 
		<br> 
		
		<label for="city"> City: </label> 
		<input type="text" th:field="*{city}" /> 
		<br> 
		
		<label for="state"> State:</label> 
		<input type="text" th:field="*{state}" /> 
		<br> 
		
		<label for="zip"> Zip Code: </label> 
		<input type="text" th:field="*{zip}" /> 
		<br>

		<h3>Here's How I'll Pay ...</h3>
		
		<label for="ccNumber"> Credit Card #: </label> 
		<input type="text" th:field="*{ccNumber}" /> 
		<br>
		
		<label for="ccExpiration"> Expiration: </label> 
		<input type="text" th:field="*{ccExpiration}" /> 
		<br> 
		
		<label for="ccCVV">CVV: </label> 
		<input type="text" th:field="*{ccCVV}" /> 
		<br>

		<input type="submit" value="Submit Order" />
	
	</form>
</body>

</html>
```

<br>

When the `processOrder()` method is called to handle a submitted order, it's given an `Order` object whose properties are bound to the submitted form fields.

```java
package tacos;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import lombok.extern.slf4j.Slf4j;

@Slf4j
@Controller
@RequestMapping("/orders")
public class OrderController {
    
    @PostMapping
    public String processOrder(Order order) {
        log.info("Order Submiteed: " + order);
        return "redirect:/";
    }
}
```
```java
package tacos;

import lombok.Data;

@Data
public class Order {
    
    private String name;
    private String street;
    private String city;
    private String state;
    private String zip;
    private String ccNumber;
    private String ccExpiration;
    private String ccCVV;

}
```

### 2.3 Validating Form Input
#### 2.3.1 Declaring Validation Rules

```java
package tacos;

import java.util.List;

import javax.validation.constraints.NotNull;
import javax.validation.constraints.Size;

import lombok.Data;

@Data
public class Taco {
    
    @NotNull
    @Size(min=5, message="Name must be at least 4 characters long")
    private String name;
    
    @Size(min=1, message="You must choose at least 1 ingredient")
    private List<String> ingredients;

}
```
```java
package tacos;

import javax.validation.constraints.Digits;
import javax.validation.constraints.NotBlank;
import javax.validation.constraints.Pattern;

import org.hibernate.validator.constraints.CreditCardNumber;

import lombok.Data;

@Data
public class Order {
    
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

}
```

#### 2.3.2 Performing Validation at Form Binding

```java
package tacos;

import javax.validation.Valid;

import org.springframework.stereotype.Controller;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import lombok.extern.slf4j.Slf4j;

@Slf4j
@Controller
@RequestMapping("/design")
public class DesignTacoController {

    @PostMapping
    public String processDesign(@Valid Taco design, Errors errors) {
        
        if(errors.hasErrors()) return "design";
        
        log.info("Processing design: " + design);
        
        return "redirect:orders/current";
    }

}
```
```java
package tacos;

import javax.validation.Valid;

import org.springframework.stereotype.Controller;
import org.springframework.validation.Errors;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;

import lombok.extern.slf4j.Slf4j;

@Slf4j
@Controller
@RequestMapping("/orders")
public class OrderController {
    
    @PostMapping
    public String processOrder(@Valid Order order, Errors error) {
        
        if(error.hasErrors()) return "orderForm";
        
        log.info("Order Submiteed: " + order);
        
        return "redirect:/";
    }
}
```

#### 2.3.3 Displaying Validation Errors 

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
	xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Taco Cloud</title>
</head>

<body>


	<form method="POST" th:action="@{/orders}" th:object="${order}">

		<h1>Order Your Taco Creations!</h1>

		<img th:src="@{/images/TacoCloud.jpeg}" /> <a th:href="@{/design}"
			id="another"> Design Another Taco</a> <br>


		<div th:if="${#fields.hasErrors()}">
			<span class="validationError">Please correct the problems below and resubmit</span>
		</div>

		<h3>Deliver my taco masterpieces to ...</h3>
		
		<label for="name">Name: </label> <input type="text" th:field="*{name}" />
		<span class="validationError" th:if="${#fields.hasErrors('name')}" th:errors="*{name}"> Name Can't be Empty </span> 
		<br> 
		
		<label for="street"> Street Address: </label> 
		<input type="text" th:field="*{street}" /> 
		<span class="validationError" th:if="${#fields.hasErrors('street')}" th:errors="*{street}"> Street Can't be Empty </span> 
		<br> 
		
		<label for="city"> City: </label> 
		<input type="text" th:field="*{city}" /> 
		<span class="validationError" th:if="${#fields.hasErrors('city')}" th:errors="*{city}"> City Can't be Empty </span> 
		<br> 
		
		<label for="state"> State:</label> 
		<input type="text" th:field="*{state}" /> 
		<span class="validationError" th:if="${#fields.hasErrors('state')}" th:errors="*{state}"> State Can't be Empty </span> 
		<br> 
		
		<label for="zip"> Zip Code: </label> 
		<input type="text" th:field="*{zip}" />
		<span class="validationError" th:if="${#fields.hasErrors('zip')}" th:errors="*{zip}"> Zip Code Can't be Empty </span>  
		<br>

		<h3>Here's How I'll Pay ...</h3>
		
		<label for="ccNumber"> Credit Card #: </label> 
		<input type="text" th:field="*{ccNumber}" />
		<span class="validationError" th:if="${#fields.hasErrors('ccNumber')}" th:errors="*{ccNumber}"> CC Number Error </span> 
		<br>
		
		<label for="ccExpiration"> Expiration: </label> 
		<input type="text" th:field="*{ccExpiration}" />
		<span class="validationError" th:if="${#fields.hasErrors('ccExpiration')}" th:errors="*{ccExpiration}"> CC Expiration Date Invalid </span>  
		<br> 
		
		<label for="ccCVV">CVV: </label> 
		<input type="text" th:field="*{ccCVV}" />
		<span class="validationError" th:if="${#fields.hasErrors('ccCVV')}" th:errors="*{ccCVV}"> CVV Invalid </span>  
		<br>

		<input type="submit" value="Submit Order" />
	
	</form>
</body>

</html>
```

### 2.4 Working with View Controllers

```java
package tacos;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.ViewControllerRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void addViewControllers(ViewControllerRegistry registry) {
        registry.addViewController("/").setViewName("home");
    }

}
```