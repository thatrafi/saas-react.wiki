# React Router
The routing for this project uses the latest version of react router ( version 6.3.0 ). To see the full documentation of this version you can refer to this site [React Router Docs](https://reactrouter.com/docs/en/v6)

# Files
All the code files related about the routing is in src/route folder.

## data.json
To create dynamic route, it's required to provide a json file which contains routing information for this project
`{
        "title": "Home",
        "path": "/",
        "isHiddenNav": false,
        "component": "home"
    }`
above is the example of route object
1. title : title of the page
2. path : the url segment for the page
3. isHiddenNav : is a flag to determine whether the route is displayed to the navbar or not
3. component : component that should render to this route. it's represented with **component registry key**

## registry.js
A javascript file to associate a component to a key, so you can access the component through that key 
`const componentRegistry = {
  pricing: <PricingPage />,
}`

## routes.js
A helper file to help navigation. it has some functions such as
### createRoutes()
this function requires a route information in json file and will create a jsx route element from react-router-dom for this application
### pathTo(comp,parameter)
the function will create a string path to be used for navigating different URLs & If the URL contains parameters and it’ll be replaced by provided configurations. It has 2 arguments :
1. comp : the component registry key
2. parameter : some additional information for the URL and defined in object i.e `{ userId : 1}`

if the component key is not found or it has unmatched parameters it will always return default path '/'