Welcome to the challenge-he-got-money-alert wiki!

BASE API URL: http://77.81.165.2:8081/api/app.php [/app_dev.php for visual crashes]

APIs:

- POST /authorize/login
  {"email":"this@example.com","password":"gibberish"}
  expect back: {"token":"xxxxx"}

- POST /authorize/register
  {"email|":"","name":"","type":"","identifier":""}
  expect back: {"results":{"id":xx}} OR {"error":{"key":"value"}}