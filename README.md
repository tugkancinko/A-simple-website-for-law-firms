# A-simple-website-for-law-firms
A simple website for law firms

This is a simple ASP.NET Core web application for a lawyer website.

## Running Locally

1. Ensure you have .NET 6 or later installed.
2. Navigate to the WebApplication1 directory.
3. Run `dotnet run`.
4. Open your browser to `http://localhost:5161`.

## Deployment

### To Azure App Service

1. Create an Azure App Service.
2. Publish the app using Visual Studio or CLI:
   - `dotnet publish -c Release -o ./publish`
3. Deploy the `./publish` folder to Azure.

### To IIS

1. Install IIS on Windows.
2. Publish the app: `dotnet publish -c Release -o ./publish`
3. Create a new website in IIS pointing to the `./publish` folder.
4. Ensure the application pool is set to "No Managed Code".

### Other Hosting

The published folder can be deployed to any web server that supports ASP.NET Core hosting.
