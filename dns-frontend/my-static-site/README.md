# My Static Site

This project is a simple static site that serves as an entry point for web applications. 

## Project Structure

```
my-static-site
├── public
│   └── index.html
└── README.md
```

- **public/index.html**: The main HTML file for the static site.
- **README.md**: Documentation for the project.

## Deployment

To configure the output directory for your Vercel deployment, create a `vercel.json` file in the root of your project with the following content:

```json
{
  "outputDirectory": "public"
}
```

This configuration specifies that the output directory for your project is the `public` folder. Make sure to commit this file to your GitHub repository before redeploying to Vercel.