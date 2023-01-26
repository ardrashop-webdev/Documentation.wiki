# Installation

The package manager used in the project is [npm](https://www.npmjs.com/). To install the dependencies:

```bash
npm install
```

# Running the application

To start the development server for the application:

```bash
npm run dev
```

# Installing a dependency

To install a dependency:

```bash
npm install <library_name>
```

# Deployment

The website is deployed using [Firebase](https://firebase.google.com/). To deploy the website, run the following command:

First, we need to build the website:

```bash
npm run build
```

Now, we need to export the the built files to /out folder:

```bash
npm run export
```

Finally, we need to deploy the website. To perform the deployment we need to commit the changes to the master branch. The deployment is done automatically by github actions.

Open \<Your Name>.dev.ardrashop.com with your browser to see the live result.

