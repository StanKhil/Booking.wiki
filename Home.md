# Booking Application

**Booking** is a desktop hotel reservation system developed using **C#**, **WPF**, and **Entity Framework Core**.  
It provides a user-friendly interface for browsing, filtering, and booking various types of accommodations such as hotels, apartments, houses, and villas.  
The application supports sorting by price and rating, along with filtering by country, city, and accommodation type.

---

## ✨ Features

- **Accommodation Browsing**:  
  Users can view a list of available properties with images, descriptions, and prices.

- **Filtering Options**:  
  Filter accommodations by country, city, and type (hotel, apartment, house, villa).

- **Sorting Mechanism**:  
  Sort the list of properties by price or average rating in ascending or descending order.

- **Detailed View**:  
  Click on a property to view more detailed information.

- **User Commands**:  
  Implement commands for viewing property details and applying filters/sorts.

---

## 🛠 Technologies Used

- **C#** – Primary programming language for application logic.
- **WPF (Windows Presentation Foundation)** – Used for building the user interface.
- **Entity Framework Core** – Object-relational mapper for database interactions.
- **MVVM Pattern** – Architectural pattern to separate concerns and facilitate unit testing.

---

## 🗂 Project Structure

Booking/  
├── Views/Scenes/  
###  UI for displaying accommodations

├── ViewModels/  
###  Handles data binding and commands

├── Models/  
###  Data retrieval and sorting logic

├── Data/Entities/  
###  Entity classes (models)

└── Data/DataContext.cs  
###  EF Core DbContext



---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/StanKhil/Booking.git
```
---

## 🚀 Getting Started

###  - Set Up the Database 

###  - Make sure you have a SQL Server instance running.

###  - Update the connection string in DataContext.cs to point to your database.

### - Create trigger for Feedbacks 
```bash
CREATE TRIGGER FeedbacksTrigger
ON Feedbacks
AFTER INSERT, DELETE, UPDATE
AS
BEGIN
	SET NOCOUNT ON;
	DECLARE @r INT;
	DECLARE @d INT;
	DECLARE @p INT;
	DECLARE @m INT;
	DECLARE @id UNIQUEIDENTIFIER;
	SET @r = ( SELECT COALESCE( SUM(Rate), 0 ) FROM inserted ) ;
	SET @d = ( SELECT COALESCE( SUM(Rate), 0 ) FROM deleted  ) ;
	SET @p = ( SELECT COUNT(Rate) FROM inserted ) ;
	SET @m = ( SELECT COUNT(Rate) FROM deleted  ) ;
	SET @id = COALESCE( (SELECT RealtyId FROM inserted), (SELECT RealtyId FROM deleted) );

	IF( EXISTS( SELECT Id FROM AccRates WHERE RealtyId = @id) )

		UPDATE AccRates
		SET 
			AvgRate = (AvgRate * CountRate + @r - @d) / (CountRate + @p - @m),
			CountRate = CountRate + @p - @m,
			LastRatedAt = CURRENT_TIMESTAMP
		WHERE
			RealtyId = @id;

	ELSE 

		INSERT INTO AccRates VALUES
			( NEWID(), @id, @r, @p, CURRENT_TIMESTAMP ) ;
END;
```

###  - Apply migrations and update the database using EF Core tools:

```bash
dotnet ef database update
```

## Build and Run the Application
### - Open the solution in Visual Studio.

### -  Restore NuGet packages.

### - Build the solution.

### - Run the application.

## 📖 Usage
### Filtering:
Use the combo boxes at the top to filter accommodations by country, city, and type.

### Sorting:
Select the sorting criteria (price or rating) and order (ascending or descending) using the provided controls.

### Viewing Details:
Click on the "View" button of a property to see more details.

## 🤝 Contributing
### Contributions are welcome!
Please fork the repository and submit a pull request for any enhancements or bug fixes.

## 📄 License
### This project is licensed under the MIT License.
See the [LICENSE](https://github.com/StanKhil/Booking/blob/master/LICENSE.txt) file for details.

## I hope there won't be any problems!
