# MazeBank

MazeBank is a desktop banking application developed collaboratively using Java and JavaFX. The application provides banking features such as account management, client authentication, deposits, transactions, and data persistence.

## Technologies

- Java
- JavaFX
- FXML
- CSS
- SQLite

## Heru Khoerudin's Contributions

I contributed to the development of the MazeBank desktop banking application, focusing on JavaFX user interface development, banking functionality, data persistence, and client account management.

### JavaFX User Interface

- Developed graphical components for the banking application using JavaFX.
- Designed and structured application layouts using FXML, VBox, controls, labels, and icons.
- Implemented CSS styling for JavaFX UI components.
- Customized ListView and cell components for displaying clients and transactions.
- Created custom cell factories and transaction/client cell controllers.
- Configured UI elements, icons, sizes, and transaction display components.

### Banking Features

- Implemented account types for Admin and Client users.
- Configured account type properties and listeners.
- Implemented deposit functionality in the Admin section.
- Developed transaction-related components and transaction models.
- Added transaction message properties and transaction display handling.
- Implemented checking account functionality with transaction limits.

### Data Persistence

- Implemented data persistence using SQLite.
- Established database connectivity and database-related model functions.
- Implemented account and client data persistence.
- Added handling for converting persisted date values into `LocalDate`.

### Client Account & Authentication

- Implemented client data fields and account management.
- Developed client login validation and credential evaluation.
- Implemented client login status handling.
- Added checking and savings account objects for client accounts.
- Implemented database access for client authentication.
- Added handling for different client login scenarios.

### Code Structure & Error Handling

- Implemented observable value listeners and corresponding switch-case logic.
- Replaced string-based account types with enums to improve type safety and reduce invalid values.
- Developed and organized model classes for transactions, accounts, and clients.
- Implemented the Singleton pattern for the application model.
- Added handling for empty data conditions and application errors.

## Collaboration

This project was developed collaboratively. Individual contributions can be reviewed through the repository's commit history.
