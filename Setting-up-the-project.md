## 1. This Project uses the free weather API from [www.weatherapi.com](www.weatherapi.com)

## 2. In order to be able to use this Project, you need to first install the environments folder with this command:
```
ng generate environments
```
## 3. this will generate a new folder called "environments" 

## 4. then we will need to add the following environment variables into both of our files inside the folder:
```
apiUrl: 'http://api.weatherapi.com/v1/'
```
```
api_key: your personal weatherapi key
```
## 5. Now your project is ready and you can run it with:
```
ng serve 
```