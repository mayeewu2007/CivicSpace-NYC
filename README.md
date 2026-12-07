# CivicSpace-NYC
Transforming Static Municipal Directories into an AI-Assisted Public Space & Permitting Prototype

1. What the Project Does

    CivicSpace NYC is an open-source civic technology prototype that makes municipal public spaces easier to discover and access.
    
    The platform integrates official NYC Open Data with cloud-based services and an AI-powered assistant to provide a unified experience for:
    
    Discovering DCAS-managed public buildings across all five NYC boroughs.
    
    Searching and filtering facilities based on location, capacity, square footage, and accessibility.
    
    Checking potential scheduling conflicts against NYC permitted event information.
    
    Simulating venue reservations while preventing overbooking.
    
    Generating digital permit confirmation receipts.
    
    Interacting with an AI assistant using natural language to explore available facilities and initiate simulated reservations.
    
    The application is built using ASP.NET Core (.NET 8), Azure Cosmos DB, Azure Blob Storage, Azure OpenAI, and Docker.

2. Why the Project Is Useful

    Municipal information is often distributed across multiple government websites and public data sources, making it difficult for residents to identify and access available public resources.
    
    CivicSpace NYC demonstrates how open government data, cloud technologies, and AI can work together to make civic information more accessible and actionable.
    
    The project aims to:
    
    Improve public access to information about municipal facilities.
    
    Reduce the effort required to search across fragmented government directories.
    
    Help residents identify potential event scheduling conflicts.
    
    Demonstrate how AI can simplify interactions with public-sector information.
    
    Explore opportunities for modernizing municipal service discovery and digital engagement.
    
    By combining public data with AI-assisted discovery, CivicSpace NYC demonstrates a potential approach to making government resources more transparent, accessible, and user-friendly.

3. How to Get Started

    CivicSpace NYC supports a containerized local development environment using Docker Compose.
    
    Prerequisites:
    
    Docker Desktop with Docker Compose.
    
    .NET 8 SDK (for local development outside Docker).
    
    Azure OpenAI credentials and configuration for AI functionality.
    
    Getting Started:
    
    Clone the GitHub repository.
    
    Configure the required environment variables and application settings.
    
    Start the application using Docker Compose.
    
    Access the application through the locally configured endpoint.
    
    For detailed installation instructions, environment configuration, API documentation, and troubleshooting, refer to the project documentation.
    
    Note: AI functionality requires valid Azure OpenAI configuration. Reservation availability, bookings, and permit receipts are simulated and are not connected to actual NYC agency approval systems.

4. Where to Get Help

    If you have questions, encounter issues, or want to suggest improvements:
    
    GitHub Issues: Report bugs, technical issues, or feature requests.
    
    GitHub Discussions: Share ideas and discuss potential enhancements.
    
    Project Documentation: Review setup instructions, architecture, and implementation details.
    
    When reporting an issue, include a description of the problem, steps to reproduce it, and relevant error messages.

5. Maintainers and Contributors

    CivicSpace NYC is an independent open-source civic technology prototype developed for NYC Open Data Week & School of Data 2027.
    
    The project welcomes developers, data engineers, civic technology enthusiasts, and contributors interested in open government data, AI applications, cloud architecture, and digital public services.
    
    Contributions may include:
    
    Improving application functionality and user experience.
    
    Expanding NYC Open Data integrations.
    
    Enhancing AI assistant capabilities and reliability.
    
    Improving system architecture, security, and performance.
    
    Adding documentation, testing, and new features.
  
    To contribute, submit a GitHub issue or pull request following the repository's contribution guidelines.
