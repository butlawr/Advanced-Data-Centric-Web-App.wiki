## Description
Write a Spring Boot MVC application that allows a logged-in user to manage customers,
books and loans in an online library.

## Requirements
The application should be written in Spring Boot based on the skeleton application available
on Moodle and should use the Spring MVC n-tier architecture – Controllers, Services,
Repositories, Views, with the appropriate data/logic in each tier.
The Model for the application consists of three objects:
* Customer
  * Customer ID
  * Customer Name
  * Load Period
* Book
  * Book ID
  * Title
  * Author
* Loan
   * Loan ID
   * Customer ID
   * Book ID
   * Due Date

## Functionality
Users can navigate to different views that will display book, customer and loans information.