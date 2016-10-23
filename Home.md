Welcome to the challenge-he-got-money-alert wiki!

BASE API URL: http://77.81.165.2:8081/api/app.php [/app_dev.php for visual crashes]

APIs:

- POST /authorize/login
  {"email":"this@example.com","password":"gibberish"}
  expect back: {"token":"xxxxx"}

- POST /authorize/register
  {"email|":"","name":"","type":"","identifier":""}
  expect back: {"results":{"id":xx}} OR {"error":{"key":"value"}}
  
  Register email has a backlink to http://77.81.165.2:8180#confirmRegister?registerConfirmToken={{ registerConfirmToken }}

- PUT /authorize/register/confirm
  {"registerConfirmToken":"xasdafa","password":"Xfactor1"}
  - Password Validations: minimum 8 characters, one uppercase, one lowercase, one digit

- GET /entities

- GET /watchers/{id}
  all general info for watchers (including formated debtors and debts)

- GET /notifiers/{id}
  all general info for watchers (including formated debtors and debts)

- POST /watchers/debtors/save
  watcher save new Debtor

- POST /watchers/debts/save
  watcher save new Debt for Debtor

- 