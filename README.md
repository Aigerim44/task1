<h1>Overview</h1>
<h4>The goal of this project is to become familiar with the basics of Spring Boot, including:</h4>
<ul>
  <li> creating a Spring Boot project from scratch,</li>
  <li>writing a simple Spring controller,</li>
  <li>handling HTTP GET requests,</li>
  <li>using the @ResponseBody annotation,</li>
  <li>returning both plain text and HTML views,</li>
  <li>understanding the basic idea of the MVC (Model–View–Controller) pattern.</li>
</ul>

This application contains a very simple backend and a minimal frontend built with Thymeleaf.


<h1>Project Structure</h1>
<h4>The project follows a standard Spring Boot structure:</h4>
<ul>
  <li>controller package – contains the controller class responsible for handling HTTP requests</li>
  <li>resources/templates – contains Thymeleaf HTML templates</li>
  <li>resources/static – contains static files such as images</li>
  <li>Application class – main entry point of the Spring Boot application</li>
</ul>

<h1>How the Application Works</h1>
<ul>
<li>Running the Application</li>
<p>After starting the application, Spring Boot runs an embedded server on: 
  <b>http://localhost:8080</b>
</p>
<li>First Controller and Plain Text Response</li>
The first controller handles a simple HTTP GET request and returns plain text.
Endpoint:
<b>GET /hello</b>
<p>Description: This endpoint returns a simple text response directly in the browser.</p>
<p>Important annotation: @ResponseBody is used to tell Spring that the returned value should be written directly to the HTTP response body, instead of rendering a view.</p>

<li>Returning an HTML View (MVC)</li>
The application is then extended to return an HTML page using the MVC pattern.
Endpoint:
<b>GET /greeting</b>
<p>Description: This endpoint returns a Thymeleaf view (greeting.html) instead of plain text. Spring resolves the view name and renders the HTML page.
</p>

 <li>Thymeleaf Template</li>
The greeting.html file is located in:
src/main/resources/templates
This file represents a simple frontend view and may include:
static text,
dynamic data passed from the controller,
images loaded from the static directory (for example, a logo).
</ul>
<h1>MVC Pattern Explanation</h1>
This project demonstrates the basic idea of the MVC pattern:
<ul>
    <li>Controller – handles HTTP requests and decides what response to return</li>
    <li>View – HTML template rendered by Thymeleaf</li>
    <li>Model – data passed from the controller to the view</li>
  </ul>
Even though this project is simple, it shows how backend logic and frontend presentation are separated.

<img width="1920" height="1080" alt="Снимок экрана (51)" src="https://github.com/user-attachments/assets/af098c68-6af9-41a8-abf0-33e3aa9ef229" />This screenshot displays the Spring MVC Controller.

It is annotated with @Controller.

It contains the greeting method, which handles GET requests mapped to the path /greeting.

The method accepts an optional request parameter (@RequestParam) named name, which defaults to "Vistula".

It adds the retrieved or default name value to the Model object.

It returns the string "greeting", instructing Spring to render the Thymeleaf template named greeting.html.

A commented-out method that would return a simple string, suggesting it was being tested or was previously configured as a @RestController.

<img width="1920" height="1080" alt="Снимок экрана (52)" src="https://github.com/user-attachments/assets/9d0d40f8-f431-44b5-85a5-58ff5c502307" />

This is the main class of the Spring Boot application, annotated with @SpringBootApplication. It contains the public static void main method, which launches the application by calling SpringApplication.run(Task1Application.class, args). This is the standard entry point for any Spring Boot application.

<img width="1920" height="1080" alt="Снимок экрана (53)" src="https://github.com/user-attachments/assets/6b01d141-2aa5-45c1-95f7-e712f2093979" />

This is the Spring Boot configuration file. It contains one setting: spring.application.name=task1. This line sets the name of the application, which is typically visible in the startup logs.

<img width="1920" height="1080" alt="Снимок экрана (54)" src="https://github.com/user-attachments/assets/3afd2bf9-82df-4a1c-ad95-b73530661c24" />

This is an IntelliJ IDEA HTTP testing file.

It defines a GET request to http://localhost:8080/greeting?name={{$random.alphanumeric(3)}}.

This demonstrates how the user plans to test the created endpoint by passing a random 3-character alphanumeric value as the name parameter to dynamically generate the greeting.

<img width="1920" height="1080" alt="Снимок экрана (55)" src="https://github.com/user-attachments/assets/74427d6e-638c-4219-88a9-98676856b497" />

This is the Thymeleaf HTML template, located under src/main/resources/templates.

It uses the th:text attribute to display dynamic content passed by the controller.

The line <h3>Hello, ${name}!</h3> (using Thymeleaf syntax) renders the heading, utilizing the value of the name variable from the model.

It also includes static text and an <img> tag referencing the image images/vistula.jpg, which is expected to be located in the static resources directory (static).
<img width="1920" height="1080" alt="Снимок экрана (56)" src="https://github.com/user-attachments/assets/65af5190-1f4f-4dac-8d8c-c1b4baad2cce" />

This screenshot shows that the Spring Boot application has successfully started.

The logs display the Spring Boot banner (v4.6.0).

It contains informational messages (INFO) indicating that the embedded Tomcat Web Server is starting.

The final message, Started Task1Application, confirms the successful launch, and the application is now ready to handle requests.

<img width="1920" height="1080" alt="Снимок экрана (57)" src="https://github.com/user-attachments/assets/bd0fbe5d-7979-401f-8f2e-7d39a3625d31" />

This screenshot shows the result of running the application, displayed in a web browser.

The greeting.html Thymeleaf template has been successfully rendered.

The heading "Hello, Vistula!" confirms that Thymeleaf used the default value for the name parameter (since no parameter was specified in the URL).

It confirms that the static content (the vistula image) was loaded correctly.

<h1>Conclusion</h1>
This project is a basic introduction to Spring Boot and MVC. It confirms that:
the application starts correctly, HTTP requests are handled properly, responses can be returned as plain text or HTML views,the project structure follows Spring Boot best practices.
This project serves as a foundation for further development, including REST APIs and database integration in the next tasks.











