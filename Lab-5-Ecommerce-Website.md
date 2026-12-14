# Lab 5 – Build a Mini E-commerce Website with Claude Code and .NET

**Duration:** 45 minutes
**Tools:** VS Code, Claude Code, .NET 10 SDK, PowerShell (or any terminal)  
**Project:** ShopLite – Mini E-commerce Store  
**Focus:** Project exploration, prompt engineering, and backend development

---

## 1. Lab overview

In this lab, participants will use Claude Code to understand, plan, build, run, and review a small e-commerce application. The application will expose a product catalogue through an ASP.NET Core Web API and display the products in a simple browser storefront.

The goal is not to build a production e-commerce platform. The goal is to practise directing Claude Code through a realistic development task and reviewing the code it generates.

### Business scenario

ShopLite is a small online store that wants to launch a basic product catalogue. Customers should be able to view available products and add products to a simple shopping cart. Store administrators need backend APIs to create, view, update, and delete products.

The development team wants to use Claude Code to accelerate repository understanding, requirement analysis, backend implementation, validation, testing, and documentation.

### Expected outcome

By the end of this lab, participants should be able to:

- Explore and explain an unfamiliar .NET project using Claude Code.
- Write clear prompts with context, requirements, constraints, and acceptance criteria.
- Ask Claude Code to plan before changing files.
- Build a product CRUD API using controller, service, and model layers.
- Add input validation and consistent error responses.
- Run and verify the application from the terminal.
- Generate a simple storefront and project documentation.
- Review Claude Code's changes rather than blindly accepting them.

### Scope of the 45-minute demo

The lab builds the following small application:

1. **Product catalogue API:** List, retrieve, create, update, and delete products.
2. **Layered backend:** Controller, service, model, and request DTOs.
3. **Validation:** Product name, price, stock, and category checks.
4. **Storefront:** A simple HTML/CSS/JavaScript page that loads products from the API and supports a browser-only cart counter.
5. **Documentation:** README and API usage examples.

**Deliberate simplifications:** Product data is stored in memory and resets when the application restarts. The cart exists only in the browser. Authentication, payment processing, order fulfilment, and database persistence are outside this 45-minute exercise.

---

## 2. Prerequisites and environment setup

### Required software

| Software | Requirement | Purpose |
|---|---|---|
| .NET SDK | .NET 10 SDK | Create, build, and run the ASP.NET Core application |
| Visual Studio Code | Current version | Code editor |
| Claude Code | VS Code extension or CLI | AI-assisted project exploration and development |
| PowerShell | Windows PowerShell 5.1 or PowerShell 7+ | Run commands and test API endpoints |
| Browser | Edge, Chrome, or Firefox | View the storefront |

.NET 10 is used in this lab because it is a supported Long Term Support release. Participants should confirm that the .NET 10 SDK is installed before beginning.

### Step 1 – Verify the .NET SDK

Open a new VS Code terminal and execute:

```powershell
 dotnet --version
 dotnet --list-sdks
```

**Command explanation:**

- `dotnet --version` displays the SDK version selected by the current directory.
- `dotnet --list-sdks` lists all SDKs installed on the machine.
- Confirm that a `10.0.xxx` SDK is listed. A newer SDK may also be installed; use .NET 10 for this lab so all participants follow the same target framework.

If .NET 10 is missing, install it from the official [.NET 10 download page](https://dotnet.microsoft.com/en-us/download/dotnet/10.0), then reopen the terminal.

### Step 2 – Verify Claude Code

```powershell
claude --version
```

If the CLI is installed, the command displays its version. If participants use only the Claude Code VS Code extension, open the Claude Code view in VS Code and verify that they can start a session. The CLI is useful for this lab because it can be launched from the project terminal.

### Step 3 – Create the project

In the VS Code terminal, run:

```powershell
mkdir ShopLite-Training
cd ShopLite-Training
dotnet new webapi --use-controllers --framework net10.0 --name ShopLite
cd ShopLite
code .
```

**Command explanation:**

| Command | Explanation |
|---|---|
| `mkdir ShopLite-Training` | Creates a workspace folder for the lab. |
| `cd ShopLite-Training` | Moves into the workspace folder. |
| `dotnet new webapi` | Creates a new ASP.NET Core Web API project from the .NET template. |
| `--use-controllers` | Creates a controller-based API rather than a Minimal API. |
| `--framework net10.0` | Targets .NET 10. |
| `--name ShopLite` | Names the generated project `ShopLite`. |
| `cd ShopLite` | Moves into the generated project folder. |
| `code .` | Opens the current folder in VS Code. If the `code` command is unavailable, use **File → Open Folder** in VS Code and select the `ShopLite` folder. |

Wait for VS Code to finish loading the project. If prompted to trust the workspace, select the appropriate trust option for this training project.

### Step 4 – Restore and build the starter project

```powershell
dotnet restore
dotnet build
```

**Command explanation:**

- `dotnet restore` downloads and resolves NuGet dependencies declared by the project.
- `dotnet build` compiles the project and reports compilation errors or warnings.

Do not proceed until the starter project builds successfully.

---

## 3. Understand the project with Claude Code (5 minutes)

Start Claude Code from the project terminal:

```powershell
claude
```

Alternatively, open the Claude Code extension inside VS Code. Ensure that the active workspace is the `ShopLite` project folder.

### Exercise 1 – Ask Claude Code to explain the starter project

Use the following prompt:

```text
Act as a senior .NET developer and mentor.

Analyze the current ShopLite ASP.NET Core Web API project.
Do not modify any files.

Explain:
1. The purpose of each important folder and file.
2. The role of Program.cs.
3. How dependency injection is configured.
4. How controllers receive HTTP requests.
5. How the project is built and started.
6. Where models, services, and controllers should be placed
   for a product catalogue feature.
7. How the existing OpenAPI configuration can be used
   to inspect the API.

Finish with a simple request-flow explanation:
Browser/client -> Controller -> Service -> Model/data store -> Response.
```

### Trainer explanation

Ask participants to locate these files in Solution Explorer:

| File/folder | Purpose |
|---|---|
| `Program.cs` | Configures services, middleware, and application startup. |
| `ShopLite.csproj` | Defines the target framework and project dependencies. |
| `Controllers/` | Contains classes that handle HTTP requests and return HTTP responses. |
| `appsettings.json` | Stores application configuration values. |
| `Properties/launchSettings.json` | Contains local development launch profiles and URLs. |

The exact starter files can vary slightly depending on the installed SDK template. Ask Claude Code to explain the files that actually exist rather than assuming a fixed template layout.

**Checkpoint:** Participants should be able to explain how an HTTP request reaches a controller and how the application is started.

---

## 4. Prompt engineering: Plan the e-commerce feature (5 minutes)

Before asking Claude Code to write code, provide the business context and ask it to create an implementation plan.

### Exercise 2 – Requirement and plan prompt

```text
We are building ShopLite, a small e-commerce application.

Business requirement:
Customers must be able to view a product catalogue.
Store administrators must be able to manage products through REST APIs.

Implement the product catalogue with these fields:
- Id: integer, generated by the application
- Name: required string, maximum 100 characters
- Description: optional string, maximum 500 characters
- Price: decimal, must be greater than zero
- Stock: integer, cannot be negative
- Category: required string, maximum 50 characters

Required API operations:
- GET /api/products       - list all products
- GET /api/products/{id}  - retrieve one product
- POST /api/products     - create a product
- PUT /api/products/{id} - update a product
- DELETE /api/products/{id} - delete a product

Technical constraints:
- Use ASP.NET Core Web API with controllers.
- Follow controller, service, and model separation.
- Use dependency injection for the service.
- Use an in-memory data store for this short demo.
- Add request validation and meaningful HTTP status codes.
- Seed at least four sample products.
- Do not add authentication, payments, or database packages.

First, inspect the existing project and propose:
1. Files to create or update.
2. Responsibilities of each layer.
3. API request and response examples.
4. Validation rules and error cases.
5. A short implementation sequence.

Do not modify files yet. Wait for my review of the plan.
```

### Discuss prompt engineering

Point out the prompt structure:

- **Role:** Senior .NET developer.
- **Context:** ShopLite e-commerce application.
- **Business requirement:** Customer catalogue and administrator product management.
- **Specific requirements:** Product fields and API operations.
- **Constraints:** Controller/service/model layers, dependency injection, in-memory storage, no payment or database.
- **Expected response:** A file-by-file implementation plan before code changes.

Ask participants what might happen if they simply prompt: *"Build me an e-commerce website."* Discuss how missing requirements can lead to over-engineering, inconsistent architecture, and unnecessary packages.

**Checkpoint:** Review the plan. Ask Claude Code to clarify any file or design decision before implementation.

---

## 5. Backend development: Build the Product CRUD API (13 minutes)

After reviewing the plan, ask Claude Code to implement the feature in small, reviewable steps.

### Exercise 3 – Generate the backend layers

Submit this prompt:

```text
Implement the approved ShopLite product catalogue plan.

Create the following structure where appropriate:

Models/Product.cs
DTOs/CreateProductRequest.cs
DTOs/UpdateProductRequest.cs
Services/IProductService.cs
Services/ProductService.cs
Controllers/ProductsController.cs

Implementation requirements:
1. Product is the domain model.
2. Use separate create and update request DTOs.
3. Keep business logic in ProductService, not in the controller.
4. Use IProductService and register ProductService through
   dependency injection in Program.cs.
5. Store products in memory and seed at least four sample items.
6. Implement all five CRUD endpoints exactly as planned.
7. Return appropriate status codes:
   - 200 for successful reads and updates
   - 201 for successful creation
   - 204 for successful deletion
   - 404 when a product is not found
   - 400 for invalid input
8. Do not introduce external NuGet packages.

Before finishing:
- Build the project.
- Fix compilation errors introduced by your changes.
- Summarize every file created or modified.
- Explain the request flow from ProductsController to ProductService.
```

### Expected architecture

```text
ShopLite/
|
|-- Controllers/
|   |-- ProductsController.cs
|
|-- DTOs/
|   |-- CreateProductRequest.cs
|   |-- UpdateProductRequest.cs
|
|-- Models/
|   |-- Product.cs
|
|-- Services/
|   |-- IProductService.cs
|   |-- ProductService.cs
|
|-- Properties/
|-- appsettings.json
|-- Program.cs
|-- ShopLite.csproj
```

Claude Code may use a slightly different but valid structure. Review the actual files and confirm the separation of responsibilities.

### Explain the layers

| Layer | Responsibility | Example |
|---|---|---|
| Controller | Handles HTTP routes, request binding, and HTTP responses. | `ProductsController` |
| Service | Contains product-management business logic. | `ProductService` |
| Model | Represents a product in the application. | `Product` |
| DTO | Defines the data accepted by create/update API requests. | `CreateProductRequest` |
| Dependency injection | Supplies the service implementation to the controller. | `IProductService` registration in `Program.cs` |

### Exercise 4 – Add validation and consistent error handling (6 minutes)

Use this prompt:

```text
Review the Product CRUD API for validation and error handling.

Implement the following improvements:
1. Product name is required and cannot exceed 100 characters.
2. Description cannot exceed 500 characters.
3. Price must be greater than zero.
4. Stock cannot be negative.
5. Category is required and cannot exceed 50 characters.
6. Use data annotations on request DTOs and ensure invalid
   requests return HTTP 400 with useful validation details.
7. Return HTTP 404 with a clear response when a product ID
   does not exist.
8. Use a consistent ProblemDetails-style response for
   unexpected server errors, without exposing stack traces
   or internal implementation details to the client.
9. Avoid duplicating validation rules in multiple layers.

Explain which validation is handled automatically by
[ApiController] and which errors need explicit handling.
Build the project and report the result.
```

**Trainer note:** `[ApiController]` enables automatic model-state validation responses for invalid request models when data annotations are used. Not-found cases still need explicit handling. Keep the error-handling implementation aligned with the project's existing middleware and .NET template.

---

## 6. Create a simple browser storefront (6 minutes)

The storefront makes the backend functionality visible to participants. It is intentionally lightweight and uses plain HTML, CSS, and JavaScript so the lab can stay focused on Claude Code and the .NET backend.

### Exercise 5 – Generate the storefront

Ask Claude Code:

```text
Create a simple responsive ShopLite storefront using
plain HTML, CSS, and JavaScript.

Create wwwroot/index.html. Keep the implementation in this
file for the short training demo.

Requirements:
1. Display the ShopLite title and a short welcome message.
2. Load products from GET /api/products using fetch().
3. Display product name, description, category, price, and stock.
4. Add an Add to Cart button to each product card.
5. Maintain a cart item count in browser memory and update
   the count when a customer adds an item.
6. Display a friendly message when no products are available.
7. Display a useful message if the API request fails.
8. Use responsive, clean styling.
9. Do not use external JavaScript or CSS libraries.

Update Program.cs to serve the default page from wwwroot
using the appropriate static-file middleware.
Do not change the existing API routes or service logic.
Build the application and summarize the changes.
```

### Explain the browser-to-backend flow

```text
Customer opens browser
        |
        v
wwwroot/index.html
        |
        | fetch('/api/products')
        v
ProductsController
        |
        v
ProductService
        |
        v
In-memory product collection
        |
        v
JSON response to browser
        |
        v
Product cards displayed on screen
```

The Add to Cart button updates a temporary browser-side counter. It does not create a persistent order or call a cart API.

---

## 7. Run and test the application (7 minutes)

### Step 1 – Build the application

```powershell
dotnet build
```

**Explanation:** Compiles the application and checks for compilation errors. If the build fails, copy the full error into Claude Code and ask it to explain the root cause before applying a targeted fix.

### Step 2 – Run the application

```powershell
dotnet run
```

**Explanation:** Starts the ASP.NET Core application. Read the terminal output and note the local HTTP or HTTPS URL shown by the application, for example `http://localhost:5000` or `https://localhost:7000`. Use the actual URL printed in your terminal in the commands below.

Keep this terminal running. Open a second VS Code terminal for API testing.

### Step 3 – Open the storefront

Open the HTTP URL shown in the terminal in a browser. The ShopLite page should load and display the seeded products.

If the browser shows a 404 page:

1. Confirm that `wwwroot/index.html` exists.
2. Confirm that `Program.cs` calls `app.UseDefaultFiles()` and `app.UseStaticFiles()` before mapping the controller endpoints.
3. Ask Claude Code to inspect the static-file configuration and fix only the required issue.

### Step 4 – Test the product APIs using PowerShell

For the examples below, replace the base URL with the actual URL from `dotnet run`. This example uses `http://localhost:5000`.

**A. Get all products**

```powershell
Invoke-RestMethod -Uri "http://localhost:5000/api/products" -Method Get
```

Explanation: Sends an HTTP GET request and displays the product collection returned by the API.

**B. Get one product**

```powershell
Invoke-RestMethod -Uri "http://localhost:5000/api/products/1" -Method Get
```

Explanation: Requests the product whose ID is `1`. Use an ID that exists in the seeded data.

**C. Create a product**

```powershell
$newProduct = @{
    name = "Wireless Headphones"
    description = "Bluetooth over-ear headphones"
    price = 2499.00
    stock = 15
    category = "Electronics"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/products" `
    -Method Post `
    -ContentType "application/json" `
    -Body $newProduct
```

Explanation:

- The PowerShell hashtable contains the new product data.
- `ConvertTo-Json` converts the hashtable into a JSON request body.
- `-Method Post` sends a create request.
- `-ContentType "application/json"` tells the API that the body is JSON.
- `-Body` supplies the JSON payload.

**D. Update a product**

```powershell
$updatedProduct = @{
    name = "Wireless Headphones - Updated"
    description = "Bluetooth headphones with improved battery life"
    price = 2699.00
    stock = 12
    category = "Electronics"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/products/1" `
    -Method Put `
    -ContentType "application/json" `
    -Body $updatedProduct
```

Explanation: Sends a PUT request to update the specified product. Use an existing product ID and match the fields expected by the update DTO.

**E. Delete a product**

```powershell
Invoke-RestMethod -Uri "http://localhost:5000/api/products/1" -Method Delete
```

Explanation: Sends a DELETE request. A successful delete should return HTTP 204 No Content. Use a disposable demo product if you want to preserve the original sample catalogue.

**F. Test validation**

```powershell
$invalidProduct = @{
    name = ""
    description = "Invalid product for validation test"
    price = -10
    stock = -2
    category = "Electronics"
} | ConvertTo-Json

Invoke-RestMethod -Uri "http://localhost:5000/api/products" `
    -Method Post `
    -ContentType "application/json" `
    -Body $invalidProduct
```

Explanation: The request deliberately contains an empty name, negative price, and negative stock. The API should reject it with HTTP 400 and return validation details. PowerShell may display a web exception for non-success HTTP responses; that is expected for this negative test.

### Step 5 – Inspect the OpenAPI document

If the generated project has OpenAPI support enabled, open:

```text
http://localhost:5000/openapi/v1.json
```

Replace the port with the actual application port. This endpoint returns the OpenAPI JSON document. The generated Web API template may not include an interactive Swagger UI by default; use the OpenAPI document or the PowerShell commands above to inspect and test the endpoints.

---

## 8. Generate project documentation and review the changes (3 minutes)

### Exercise 6 – Generate README documentation

Use this prompt:

```text
Review the completed ShopLite project and generate a README.md.

Include:
1. Project overview and business scenario.
2. Technology stack.
3. Folder structure and responsibilities.
4. Architecture and request flow.
5. Prerequisites and setup instructions.
6. Commands to restore, build, and run the project.
7. Storefront URL and API base URL.
8. Product API endpoints with HTTP methods.
9. Sample JSON for creating a product.
10. Validation rules and expected error responses.
11. Current demo limitations, including in-memory data
    and browser-only cart state.

Use only details verified from the actual project.
Do not invent endpoints or capabilities.
```

### Exercise 7 – Ask Claude Code to perform a final review

```text
Act as a senior .NET code reviewer.

Review the ShopLite changes made during this lab.
Do not modify any files.

Check:
- Controller, service, model, and DTO separation
- Dependency injection configuration
- CRUD endpoint behavior and HTTP status codes
- Input validation and not-found handling
- Error responses and sensitive information exposure
- Storefront API integration
- Build status and any obvious maintainability issues

Return:
1. Findings grouped by severity
2. Files affected
3. Recommended fixes
4. A concise summary suitable for a Git commit or pull request

Do not claim that tests were executed unless you actually ran them.
```

---

## 9. Final validation checklist

Participants should verify the following before completing the lab:

- [ ] Claude Code is available in the ShopLite workspace.
- [ ] The participant can explain the starter project and `Program.cs`.
- [ ] The participant used a plan-first prompt before implementation.
- [ ] Product model, request DTOs, service, and controller are present.
- [ ] The product CRUD endpoints build and run.
- [ ] Invalid product input is rejected with HTTP 400.
- [ ] A missing product ID returns HTTP 404.
- [ ] The browser storefront displays products from the API.
- [ ] Add to Cart updates the browser-side cart counter.
- [ ] README documentation describes the actual implementation.
- [ ] The participant reviewed Claude Code's changes.

---

## 10. Suggested 45-minute trainer timeline

| Time | Activity | Learning focus |
|---|---|---|
| 0–5 min | Create project, verify .NET SDK, and build starter app | Project setup |
| 5–10 min | Ask Claude Code to explain the repository | Project exploration |
| 10–15 min | Write and review the implementation plan | Prompt engineering |
| 15–28 min | Generate Product CRUD backend and validation | Backend development |
| 28–34 min | Generate the browser storefront | Frontend-to-backend flow |
| 34–41 min | Run application and test endpoints | Execution and verification |
| 41–45 min | Generate README and conduct code review | Documentation and responsible AI use |

**Total: 45 minutes**

### Trainer facilitation tips

- Demonstrate the first prompt, then let participants write or adapt the next prompt.
- Ask participants to review the plan before allowing Claude Code to edit files.
- Avoid accepting a large multi-file change without inspecting the diff.
- Keep the sample product data synthetic and do not include real customer information.
- If time is limited, provide the starter project and focus on the plan, CRUD implementation, API tests, and code review. Treat the storefront as a short extension.

### Discussion questions

1. Why should a developer ask Claude Code to explain a project before modifying it?
2. What makes the implementation prompt more effective than asking Claude Code to "build an e-commerce website"?
3. Why separate controller, service, model, and DTO responsibilities?
4. Why should validation be enforced by the backend even when the UI also validates input?
5. What are the limitations of an in-memory data store?
6. Which parts of the generated code must a developer review before accepting the changes?

---

## 11. Optional extension activities

Use these only if the participants complete the core lab early:

- Add a `GET /api/products/search?category=Electronics` endpoint.
- Add sorting by product price.
- Add a low-stock indicator to the storefront.
- Ask Claude Code to generate unit tests for `ProductService`.
- Ask Claude Code to create a project-level `CLAUDE.md` with coding, testing, and documentation standards.

**End of Lab 5 – ShopLite E-commerce Application**

---

## References

- [Download .NET 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [Microsoft Learn – Create a controller-based ASP.NET Core Web API](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api)
- [Microsoft Learn – .NET releases and support](https://learn.microsoft.com/en-us/dotnet/core/releases-and-support)
