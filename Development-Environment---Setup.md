## Initial Setup

Please follow the following instructions to set up the dev environment:

* Clone the git repository using : `git clone https://github.com/zshanahmed/dams.git`
* Change into directory: `cd dams`
* Install required packages and setup environment
    1. `npm install`
    2. `cd client`
    3. `npm i && npm start`
    4. `cd ..`
    5. `cd server`
    6. `npm i && npm start`

* Client side will run on `https://localhost:3000` whereas server side will run on `https://localhost:5000`

***

## Sonarqube (Automated Continual Code Inspection)
* `brew install sonarqube`
* `sonar console`
* Go to `http://localhost:9000` as soon as server is launched in the console
* Username: admin, Password: admin
* Download and install Sonar Scanner from [here](http://localhost:9000/documentation/analysis/scan/sonarscanner/)
* `sonar-scanner \
  -Dsonar.projectKey=dams \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=326146c6e5b3045b17090516322a68f2505d12a1`