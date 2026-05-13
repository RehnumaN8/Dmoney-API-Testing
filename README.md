# Dmoney-API-Testing
Few Assertion practice on Dmoney API Testing


├── Dmoney_API_Testing.postman_collection.json
├── ENV_Dmoney.postman_environment.json
└── README.md


Features Covered
Authentication
Login with valid credentials
Token generation and validation
Role verification
Response assertion testing
User Management
Create new user
Full update user
Partial update user
List all users
Search user by:
ID
Phone number
Email
Role
Transaction Management
Deposit money
Withdraw money
Send money
Merchant payment transaction
Transaction statement
Transaction search
Balance check
Transaction limit check
Balance Assertion
Balance before transaction
Balance after transaction
Customer balance assertion
Merchant balance assertion
Environment Variables

The environment file contains reusable variables for authentication, transactions, and user data handling.

Main Variables
Variable	Description
base_url	API base URL
token	Authentication token
X-AUTH-SECRET-KEY	Secret authentication key
userId	Created user ID
userPhone	Created user phone
userEmail	Created user email
depositTxnId	Deposit transaction ID
withdrawTxnId	Withdraw transaction ID
sendMoneyTxnId	Send money transaction ID
Requirements
Postman
GitHub
How to Run
1. Clone Repository
git clone https://github.com/your-username/dmoney-api-testing.git
2. Import Collection
Open Postman
Click Import
Select:
Dmoney_API_Testing.postman_collection.json
3. Import Environment
Click Import
Select:
ENV_Dmoney.postman_environment.json
4. Configure Environment

Set the following values before execution:

base_url = YOUR_API_BASE_URL
X-AUTH-SECRET-KEY = ROADTOSDET
Automated Assertions

The collection includes automated Postman test scripts for:

HTTP status code validation
Authentication validation
Response message assertion
Balance verification
Transaction validation
Dynamic variable storage
Tools Used
Postman API Platform
JavaScript (Postman Test Scripts)
