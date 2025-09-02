Collecting workspace information# Library App

## Description

**Library App** is a .NET 9.0 console-based library management system. It allows users to search for patrons, view and manage book loans, and renew memberships. Data is stored in JSON files, and the application is organized using clean architecture principles with separate layers for domain logic, infrastructure, and user interface.

---

## Project Structure

- AccelerateDevGHCopilot.sln
- src
  - `Library.ApplicationCore/`
    - Library.ApplicationCore.csproj
    - `Entities/`
      - Author.cs
      - Book.cs
      - BookItem.cs
      - Loan.cs
      - Patron.cs
      - ...
    - `Enums/`
      - MembershipRenewalStatus.cs
      - LoanReturnStatus.cs
      - LoanExtensionStatus.cs
      - EnumHelper.cs
      - ...
    - `Interfaces/`
      - IPatronRepository.cs
      - ILoanRepository.cs
      - IPatronService.cs
      - ILoanService.cs
      - ...
    - `Services/`
      - PatronService.cs
      - LoanService.cs
      - ...
  - `Library.Console/`
    - Library.Console.csproj
    - appSettings.json
    - CommonActions.cs
    - ConsoleApp.cs
    - ConsoleState.cs
    - Program.cs
    - `Json/`
      - Authors.json
      - Books.json
      - BookItems.json
      - Patrons.json
      - Loans.json
      - ...
  - `Library.Infrastructure/`
    - Library.Infrastructure.csproj
    - `Data/`
      - JsonData.cs
      - JsonPatronRepository.cs
      - JsonLoanRepository.cs
      - ...
- tests
  - `UnitTests/`
    - UnitTests.csproj
    - LoanFactory.cs
    - PatronFactory.cs
    - `ApplicationCore/`
      - `PatronService/`
        - RenewMembership.cs
      - `LoanService/`
        - ExtendLoan.cs
        - ReturnLoan.cs
      - ...

---

## Key Classes and Interfaces

- **Entities**
  - `Author`
  - `Book`
  - `BookItem`
  - `Loan`
  - `Patron`

- **Enums**
  - `MembershipRenewalStatus`
  - `LoanReturnStatus`
  - `LoanExtensionStatus`

- **Interfaces**
  - `IPatronRepository`
  - `ILoanRepository`
  - `IPatronService`
  - `ILoanService`

- **Services**
  - `PatronService`
  - `LoanService`

- **Infrastructure**
  - `JsonData`
  - `JsonPatronRepository`
  - `JsonLoanRepository`

- **Console Application**
  - `ConsoleApp`
  - `Program`
  - `CommonActions`
  - `ConsoleState`

---

## Usage

1. **Build the project:**
   ```sh
   dotnet build AccelerateDevGHCopilot.sln
   ```

2. **Run the console application:**
   ```sh
   dotnet run --project src/Library.Console/Library.Console.csproj
   ```

3. **Unit Tests:**
   ```sh
   dotnet test tests/UnitTests/UnitTests.csproj
   ```

---

## License

This project is licensed under the MIT License. See the LICENSE file for details.