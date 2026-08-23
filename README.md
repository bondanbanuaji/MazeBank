# MazeBank

MazeBank is a desktop banking application developed collaboratively using Java and JavaFX. The application provides features for account management, client authentication, deposits, transactions, and data persistence to a local database.

## Tech Stack
Java · JavaFX · FXML · CSS · SQLite

## Contributions by Heru Khoerudin

**JavaFX User Interface**
- Built banking application UI components using JavaFX, including layouts with FXML, VBox, controls, and labels
- Designed custom ListView and cell components to display client and transaction data, complete with custom cell factories and controllers
- Applied CSS styling to JavaFX UI components

**Banking Features**
- Implemented account types for Admin and Client users along with their property configurations
- Developed the deposit feature in the Admin section
- Built transaction components and models, including handling checking accounts with transaction limits

**Data Persistence**
- Implemented data connections and storage using SQLite
- Built database-related model functions for account and client data
- Handled the conversion of date values from the database to the `LocalDate` type

**Authentication & Client Account Management**
- Develop client login validation and credential verification
- Implement login status handling and various client login scenarios
- Add checking and savings account objects for clients

**Code Structure & Error Handling**
- Implemented observable value listeners using switch-case logic
- Replaced string-based account types with enums to improve type safety
- Organized model classes for transactions, accounts, and clients, and implemented the Singleton pattern in the application model

---

This project was developed collaboratively by a team. Individual contributions can be traced further through the repository’s commit history.
