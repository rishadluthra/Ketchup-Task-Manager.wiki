# Architecture and Design

Our application uses a layered architecture while making use of many common design patterns such as the Model-View-Controller (MVC) Pattern and the factory pattern. 

Our presentation layer is a JavaFX desktop application. It can be found in the **source/app** directory. This layer acts as the user interface of our application.

The business layer interacts with the business layer, which is located in the **source/service** directory. The business layer is a Ktor server that gets requests from the presentation layer and responds with the requested data.

The persistence later is also located in the **source/service** directory, and it communicates with the business layer. The persistence layer is the layer that creates all read, write, update, and delete operations in our database. It feeds all the data into the business layer for the business layer to respond to the presentation layer with.

The database layer is the **source/data.db**  file. It is an sqlite database that stores all the remote user data. Local user data is stored on the users local machine, where as all other business logic data is stored in the database layer. 

This architecture was chosen as it provides a great abstraction between all the moving parts of the application. It allows us to elegantly break down all the different logic into their own compartmentalized sections. Since we were required to have multiple pieces of software such as a gui, service, and database, the layered architecture provides an elegant solution to meet these requirements.  

![15886650000516_Layered_High_Level](https://www.oreilly.com/api/v2/epubs/9781491971437/files/assets/sapr_0102.png)

We initially started with just a business layer, as we first created the logic of the todo application, and afterward we added more pieces to this logic such as a graphical user interface, and a web service. 

One design pattern that we used is the model-view-controller design pattern. This pattern provides us with an elegant solution to receive user input, transform that input into some type of business logic, and then update the user interface according to the user input. 

This is evident in the way our GUI works. Our user interface is connected to multiple controllers. These controllers emit events when certain actions are recorded (button click, text input, etc). These controllers then interact with our web service, make the required updates, and then our model pulls these updates and changes the UI as needed. These interactions can be seen in the following files under the **source/app** directory.

* Model.kt
* AddController.kt
* main.fxml

![1_hTlpGXMh9EFefBIT9NrTDQ](https://developer.mozilla.org/en-US/docs/Glossary/MVC/model-view-controller-light-blue.png)We found that this pattern was a great solution for our requirements. Once again, this is because it provided an elegant abstraction to achieve the specific requirements of the project (syncing UIs, cloud functionality, etc). 