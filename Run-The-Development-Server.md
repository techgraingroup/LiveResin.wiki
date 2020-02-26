To run the Development Server of this Gatsby project, please follow these steps :
1. Install the gatsby-cli using `npm install -g gatsby-cli`. 
2. [Clone](https://github.com/acreageholdings/acreage-holdings-web/tree/master) the `master` branch into your local development machine.
3. Run `npm install` to install all required dependencies.
4. Please setup the required environment variabels by creating a `.env.development` file in the root folder of the project. Check [this link](https://github.com/acreageholdings/acreage-holdings-web/wiki/Environment-Variables) for detailed information about the environment variables.
5. Please make sure that the wordpress site is accessible, has a correct protocol (http or https), and already has [all required plugins installed](https://github.com/acreageholdings/acreage-holdings-web/wiki/Required-Wordpress-Plugins).
6. Run `gatsby clean` from the command line.
7. Run `npm run develop` to start the development server.
8. Gatsby will start to generate the development bundle, and once finished, please go to `http://localhost:8000`.
9. To check and query all available data via the GraphiQL tool, please go to `http://localhost:8000/__graphql`.
