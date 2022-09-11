Task is:
1.	Design tests applying test design techniques

Variant 1 - Liubomyr
1.	Equivalence partitioning and Boundary value analysis
In a system designed to work out the tax to be paid: An employee has $1000 of salary tax free. The next $500 is taxed at 10%. The next $4000 is taxed at 22%. Any further amount is taxed by 40%. Salary cannot be larger than $6000.
1.	Build equivalence classes (partitions) based on given information
2.	Stand Out boundary values
3.	Cover requirements above by tests (write test cases’ names and objectives) based on equivalence partitioning and boundary value analysis

2.	Decision tables
You take a loan in a bank. The bank gives you loan application, where you can enter the amount of the monthly re-payment or the number of years you want to take to pay it back (the term of the loan). You should infill only one of the proposed fields. If you enter both, then you will get an error message.
1.	Build decision table based on given information


3.	State transition
Customer chooses Arabica coffee from coffee machine. He selects specific sort of coffee (in this case Arabica), and enters money. If not enough money is entered, then machine will ask to enter more. If amount of money is ok, then machine will start doing coffee. If Arabica coffee is available, then customer will get coffee and his change in a minute. If there is no selected sort of coffee, then customer will get proper message and his money back.
1.	Build state transition diagram based on given information









Variant 2 - Nik
1.	Equivalence partitioning and Boundary value analysis
To have ability to buy products on web store user should register his login name on web registration page. The field for entering login name should: 
•	contain letters only 
•	to be no shorter than 4 characters 
•	to be no longer than 10 characters. 
Login names which do not meet requirements will not be allowed.
1.	Build equivalence classes (partitions) based on given information
2.	Stand Out boundary values

2.	Decision tables
If you are a new customer opening a credit card account, you will get a 15% discount on all your purchases today. If you are an existing customer and you hold a loyalty card, you get a 10% discount. If you have a coupon, you can get 20% off today (but it can't be used with the 'new customer' discount).
1.	Build decision table based on given information
2.	Cover requirements above by tests (write test cases’ names and objectives) based on decision table analysis
  
3.	State transition
User tops his friend’s mobile account using sending money option. He enters amount of money he likes to send, types mobile number and click ‘Send’. If entered amount of money is allowed and phone number format is correct, then money will be sent and user will get appropriate message. If sum of replenishment is too low or too high, then user should re-enter it. If phone number format is incorrect, then user should enter correct phone number.
1.	Build state transition diagram based on given information






Variant 3 – Iryna 
1.	Equivalence partitioning and Boundary value analysis
Internal telephone system for a company with 100 telephones has 3-digit extension numbers from 100 to 199. In a system designed to support registration of telephone number user should enter unique phone number and user’s first and last names. 
Partitions should be designed for phone number field.
1.	Build equivalence classes (partitions) based on given information
2.	Stand Out boundary values

2.	Decision tables
If you are a new customer opening a credit card account, you will get a 5% discount on all your purchases today. If you are an existing customer and works with bank more than a year, you will get a 15% discount. If you are a bank client and works with bank less than a year, you will get a 10% discount. If you have a coupon, you can get 20% off today (but it can't be used with the 'new customer' and ‘less than a year existing customer’ discounts).
1.	Build decision table based on given information

3.	State transition
User sends message using mobile phone. He enters a text of a message, and then phone number of recipient and click ‘Send’. Assume that delivery report option is enabled. If user gets positive delivery report, then message will be delivered to recipient. If not, then message will be stored on server for 12 hours. If recipient turns on the phone until 12 hours over, then message will be delivered. If not, then user will get negative delivery report and should re-send message again.
1.	Build state transition diagram based on given information
2.	Cover requirements above by tests (write test cases’ names and objectives) based on state transition analysis








Variant 4 – Nataliia F
1.	Equivalence partitioning and Boundary value analysis
In a system designed for postal services' payment: Letters up to 100g are called as ‘light letters’. Postal rates for sending the light letters up to 10g are $25. The next 40g should be played by $35. Each next 25g up to 100g should be played by an extra $10.  
Partitions should be designed for “grams”.
1.	Build equivalence classes (partitions) based on given information
2.	Stand Out boundary values
3.	Cover requirements above by tests (write test cases’ names and objectives) based on equivalence partitioning and boundary value analysis 

2.	Decision tables
If you are a new customer of Apple store and you made a purchase on $500 and more, you will get a voucher on 10% discount for today’s purchase. If your purchase worth is less than $500, then you will get a voucher on 5% discount for today’s purchase. If you are a gold customer of Apple store, then you will have 30% discount on all store assortments.
1.	Build decision table based on given information

3.	State transition
To open a visa you need to pass a list of steps in standard procedure. At first you need to get consultation or read some materials about documents which should be provided. Then you should prepare these documents according to templates and give them to tour agency for verification. If there are mistakes in the documents, they should be re-developed. If documents are prepared correctly, then you should pay $80 for consular fee and pass interview with consul. If embassy accepts documents and you passed interview successfully, then you will get visa. If not, then you will need to try again.
1.	Build state transition diagram based on given information













Variant 5 - Liza
1.	Equivalence partitioning and Boundary value analysis
A system designed for replenishing mobile phone where min replenishment is 5$ and max replenishment is 1000$. There is no commission if user enters less than 50$. User will pay 1% of replenishment when it is less than 500$.  In case the replenishment is equal or bigger than 500$, the user will pay 3% of commission.
1.	Build equivalence classes (partitions) based on given information
2.	Stand Out boundary values

2.	Decision tables
You want to buy travel card of some transport network (works during 1 month). The following types of discount exist:
- For Student – gives you 20% discount if you are student;
- Pensioner– gives you 10% discount, available if you are 60 years old and more (cannot be used with Student discount)
You can get additional 5% discount if you are buying such travel cards during the last 6 months in a row.

1.	Build decision table based on given information.
2.	Cover requirements above by tests (write test cases’ names and objectives) based on decision table analysis

3.	State transition
User wants to pay for using the Internet with Payment card. He enters amount of money he needs to pay, e-mail and press the “Next” button. If entered amount of money is not allowed the user will be asked to correct the sum. In other case will be redirected on payment page. On this page user should enter the 16-digit number of card, period of validity and code of CVV2/CVC2 and then press “Pay”. If entered info is correct user will get email-notification on his email that operation completed success. If some data were entered incorrectly, user will get error-notification on the screen and he should correct it and again press “Pay”.
1.	Build state transition diagram based on given information

 
Variant 6 – [Vita](https://github.com/nromanen/pratical_testing_2022/tree/Vitakovalchuk), Dasha
1.	Equivalence partitioning and Boundary value analysis
A system is designed to calculate the electricity cost. User can enter only an old and a new values of electricity counter and press Calc button. If data entered correctly and user consumed less than 100 kw the price of 1 kw will be 25 cents. The calculator will count 1$ per 1 kw for more than 600 kw. In another case it will count 65 cents per 1 kw.
1. Build equivalence classes (partitions) based on given information
2. Stand Out boundary values

2.	Decision tables
If you are a new client in the caffe you get a discount card with 0 points. Every time you make an order in a caffe you will receive points on the card. If you are existing customer and have on your discount card more than 5 000 points you will get 10% discounts every time you visit the caffe. If you have a Gift Coupon – you will get one-time 25% discount. This discount cannot be used with discount card but points will added to card.

1.	Build decision table based on given information.
3.	State transition
User is doing an order on the web-store. He selects some goods from the catalog and clicks on “Add to cart” button. If one/more selected goods aren’t available user will get the corresponding message and will be asked to correct the selection. If all selected goods are available user will get message: “Do you want to go to shopping cart? Yes/No”. If the user press “No” button, he will stay on the catalog of goods to continue the selection.
To complete the order user should click “Yes” and after redirection to the Cart confirm the order by entering his phone number and delivery address and clicking on “Confirm the order” button. If entered data is correct the user will get the message on his phone with short info about the order. If some entered data is incorrect, user will get an error message and will be asked to Confirm the order again.
1.	Build state transition diagram based on given information
2.	Cover requirements above by tests (write test cases’ names and objectives) based on state transition analysis


 
Variant 7 – [Misha](https://www.notion.so/Test-Design-Technique-61f43884c4eb4d71b2339b57d2f41e9c), Vika
1.	Equivalence partitioning and Boundary value analysis
Student has to get at least 20 score to successfully pass the 1st step of entrance exam and to be allowed to move to the next one. If student managed to get more than 36 score he will be automatically enrolled to the university. The maximum that he can get is 40 score. 

1.	Build equivalence classes (partitions) based on given information
2.	Stand Out boundary values
3.	Cover requirements above by tests (write test cases’ names and objectives) based on equivalence partitioning and boundary value analysis

2.	Decision tables
Supplier has a system of discounts to be provided to outlets he works with. An outlet has a constant 20% discount to any product in any order if this outlet is from the partners list. Another type of discount is a 15% discount provided for the product if more than 10 units are ordered. Besides these, the 10% discount might be provided for some products within promotional periods. The last type of discount can’t be used by outlets with constant discount.
1.	Build decision table based on given information.

3.	State transition
To buy an train e-ticket user has to select the departure and destination cities, and travel date and click “Search”. When the system finds appropriate trains user can select appropriate train for him and select a place from the list of available places. To continue the ticket ordering user enters his Last Name and First Name, e-mail and clicks “Pay”. If data is entered incorrectly error-message will be shown: “Please, re-enter your personal data”. If data entered correctly user will be redirected on payment page. On this page user should enter the 16-digit number of card, period of validity and code of CVV2/CVC2 and then press “Pay”. If entered data is correct, user will get email-notification that operation completed successfully. In other case user will get error message on the screen and will be asked to correct data and press “Pay” again.

1.	Build state transition diagram based on given information

 
Variant 8 – Nataliia V.
1.	Equivalence partitioning and Boundary value analysis
To calculate the electricity cost user should enter an old and a new values of electricity counter and press “Calc” button. It works only if values are entered correctly:
- contain only digits;
- no longer than 6 digits;
- new value is not less than an old one;

1.	Build equivalence classes (partitions) based on given information
2.	Stand Out boundary values

2.	Decision tables
E-store works with three types of customers according to the total sum of their orders: Regular, Silver and Gold. The list of products to be shown to the client is built according to the rules: products with label Silver or Gold are placed in the top of the list for corresponding types of clients. All the rest products are alphabetically sorted, except the promo products, which have the highest priority and are placed the topmost. 
1.	Build decision table based on given information.
2.	Cover requirements above by tests (write test cases’ names and objectives) based on decision table analysis

3.	State transition
User wants to replenish the account using self-service kiosk. He enters the account number and in case it is active the user is asked to enter the sum and select the way of replenishment: from the credit card or by cash. After the cash/credit card is inserted the system checks whether enough money is available (available on the credit card or inserted into the kiosk). If there is enough money the account is replenished. In other case the user is asked to correct sum or cancel the operation.

1.	Build state transition diagram based on given information

