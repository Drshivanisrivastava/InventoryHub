Reflection – InventoryHub Full-Stack Integration

Overview
This project involved building and integrating a full-stack application called "InventoryHub", consisting of a Blazor front-end and an ASP.NET Core Minimal API back-end. The goal was to enable seamless communication between both layers while handling real-world issues such as routing mismatches, CORS configuration, and JSON structure changes.

Structure:
InventoryHub--ClientApp--ServerApp--FullStackSolution.sln--Reflection.md

Key Tasks Completed
1. API Development (Back-end): ServerApp
- Built a Minimal API using ASP.NET Core.
- Created an endpoint "/api/productlist" to return product data.
- Structured JSON responses with product details including:
  - id
  - name
  - price
  - stock
  - nested category object

2. Front-end Integration (Blazor WebAssembly) ClientApp
- Developed a Blazor component to fetch and display product data.
- Used `HttpClient` to consume the API.
- Implemented JSON deserialization using `System.Text.Json`.
- Displayed data dynamically using Razor syntax.

3. Problem Solving and Debugging (with copilot help)
a. Incorrect API Route
- The front-end initially called `/api/products`.
- The back-end endpoint was `/api/productlist`.
- Fixed by updating the front-end request URL.
b. CORS Errors
- Cross-origin requests were blocked initially.
- Resolved by configuring CORS policy in the back-end:
  - Allowed all origins, headers, and methods.
c. Malformed JSON Handling
- The API response structure was modified, causing front-end issues.
- Fixed by:
  - Updating the model to include a nested `Category` object.
  - Implementing safe JSON deserialization with try-catch error handling.
d. Network Errors
- Resolved issues related to incorrect base URL configuration in `HttpClient`.
- Optimization of Code.

Learing outcomes
How client-server communication works in full-stack applications.
Importance of correct API routing and consistent naming conventions.
Role of CORS in enabling secure cross-origin communication.
How JSON structure changes affect front-end deserialization.
Debugging techniques using browser DevTools (Network & Console tabs).
Importance of proper `HttpClient` configuration in Blazor apps.


Improvements in understanding with the help of Copilot:
Debugging silent failures in API calls.
Identifying mismatches between front-end expectations and back-end responses.
Understanding how browser security policies (CORS) affect API communication.

These challenges improved my understanding of full-stack integration and real-world debugging practices.

Final key Outcome
The final application successfully:
1. Retrieves product data from the back-end API.
2. Displays it in the Blazor front-end.
3. Handles nested JSON structures.
4. Operates without CORS or network errors.

Conclusion
This project provided hands-on experience in building and debugging a full-stack application. It strengthened my understanding of API development, front-end integration, and error handling in distributed systems. The experience highlighted the importance of consistency between back-end responses and front-end expectations. Copilot helped in all the possible manner from writing to debugging.