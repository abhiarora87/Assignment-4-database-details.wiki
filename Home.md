CREATE TABLE [dbo].[Customer]
(
	[customer_id] INT NOT NULL PRIMARY KEY, 
    [Name] VARCHAR(50) NULL, 
    [Address] VARCHAR(50) NULL, 
    [Phone] VARCHAR(50) NULL, 
    [Email] VARCHAR(50) NULL
)

INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('1', 'Tom Harper', 'Land o Lakes Florida', '111-111-1111', 'abc@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('2', 'Joe Pippin', 'Land o Lakes Florida', '222-222-2222', 'abc123@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('3', 'Michelle Hall', 'Lutz Florida', '333-333-3333', 'xyz@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('4', 'Adam Cole', 'Brandon Florida', '444-444-4444', 'adam@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('5', 'Tom Cadwell', 'Dade City Florida', '555-555-5555', 'tom@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('6', 'Erik Bager', 'Lutz Florida', '555-456-2345', 'erik@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('7', 'Sam cambell', 'tampa Florida', '113-131-1411', 'sam@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('8', 'Satthesh Mannam', 'Tampa Palms Florida', '435-436-2423', 'sat@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('9', 'Thomas Hall', 'Land o Lakes Florida', '111-222-1111', 'tom@hotmail.com');
INSERT INTO Customer (customer_id, Name, Address, Phone, Email) VALUES ('10', 'Mithu Singh', 'Land o Lakes Florida', '666-111-1111', 'mithu@hotmail.com');


###################################################

CREATE TABLE [dbo].[Vehicle]
(
	[vin_number] INT NOT NULL PRIMARY KEY, 
    [make] VARCHAR(50) NULL, 
    [model_name] VARCHAR(50) NULL, 
    [model_year] VARCHAR(50) NULL, 
    [color] VARCHAR(50) NULL
)

INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('123456789', 'SUV', 'Mitusbhi Outlander', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('134534539', 'Sedan', 'Nissan Almita', '2018', 'White');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('123777789', 'SUV', 'Audi Q7', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('123456000', 'SUV', 'Audi Q5', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('123434789', 'SUV', 'Nissan Rogue', '2017', 'Red');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('224355679', 'Hatchback', 'Hyundai Elantra', '2018', 'White');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('123000089', 'SUV', 'Nissan Rogue', '2017', 'blue');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('555555789', 'Sedan', 'Audi A5', '2018', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('727456789', 'SUV', 'Honda CRV', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('888886789', 'SUV', 'Ford Escape', '2018', 'Grey');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('577736789', 'SUV', 'Kia Sorante', '2017', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('899756789', 'SUV', 'Jaguar X5', '2019', 'blue');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('123456000', 'Sedan', 'Hyundai Sonat', '2017', 'blue');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('128856789', 'SUV', 'Audi Q5', '2017', 'white');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('434346789', 'sedan', 'Honda Accord', '2018', 'White');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('999945553', 'SUV', 'Hummer H3', '2017', 'Yellow');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('647456789', 'Sedan', 'Tesla Model S', '2018', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('335346474', 'Hatchback', 'Nissan Leaf', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('757546789', 'Sedan', 'Hyundai Elantra', '2017', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('464645689', 'SUV', 'Tata Safari', '2018', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('123453489', 'SUV', 'Jeep Atlas', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('575775754', 'SUV', 'Mitusbhi Outlander', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('464565457', 'SUV', 'Infinti Qx60', '2018', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('436346465', 'Sedan', 'Nissan Sentra', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('464565475', 'SUV', 'Audi Q5', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('466456456', 'SUV', 'Jeep Atlas', '2017', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('436644775', 'Sedan', 'Hyundai Sonata', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('235345344', 'SUV', 'BMW X5', '2018', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('546456454', 'SUV', 'BMW X3', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('436464464', 'SUV', 'Hummer H2', '2017', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('436345433', 'SUV', 'Mitusbhi Outlander', '2017', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('575675857', 'SUV', 'Audi Q5', '2019', 'black');
INSERT INTO Vehicle (vin_number, make, model_name, model_year, color) VALUES ('575658684', 'SUV', 'Mitusbhi Outlander', '2019', 'black');


####################################################

CREATE TABLE [dbo].[Salesperson]
(
	[salesperson_id] INT NOT NULL PRIMARY KEY, 
    [name] VARCHAR(50) NULL, 
    [phone] VARCHAR(50) NULL, 
    [email] VARCHAR(50) NULL
)

INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('1', 'Dwight Shrute', '777-777-7777', 'dwight@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('2', 'Jim Harper', '333-777-7777', 'jim@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('3', 'Micheal Scott', '111-777-7777', 'mike@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('4', 'Pam Beasly', '222-777-7777', 'pam@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('5', 'Angela', '777-722-7727', 'angela@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('6', 'Kevin', '757-666-7777', 'kevin@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('7', 'Tody', '777-777-7666', 'toby@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('8', 'Holly', '755-777-7432', 'holly@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('9', 'Andy Bernard', '777-722-7777', 'andy@dundermufflin.com');
INSERT INTO Salesperson (salesperson_id, name, phone, email) VALUES ('10', 'Stanley', '744-712-7864', 'stanley@dundermufflin.com');



######################################################

CREATE TABLE [dbo].[Sales]
(
	[sales_id] INT NOT NULL PRIMARY KEY, 
    [sales_amt] DECIMAL NULL, 
    [commission] DECIMAL NULL, 
    [vin_number] INT NOT NULL, 
    [customer_id] INT NOT NULL, 
    [salesperson_id] INT NOT NULL, 
    FOREIGN KEY (vin_number) REFERENCES Vehicle(vin_number),
	FOREIGN KEY (customer_id) REFERENCES Customer(customer_id),
	FOREIGN KEY (salesperson_id) REFERENCES Salesperson(salesperson_id)
)

INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('1', '22000', '3000', '123456789', '1', '1');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('2', '31000', '3000', '134534539', '2', '2');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('3', '45000', '3000', '123777789', '3', '3');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('4', '21000', '3000', '123456000', '4', '4');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('5', '21000', '3000', '123434789', '5', '5');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('6', '27000', '3000', '224355679', '6', '6');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('7', '28000', '3000', '123000089', '7', '7');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('8', '22000', '3000', '555555789', '8', '8');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('9', '12000', '3000', '727456789', '9', '9');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('10', '42000', '3000', '888886789', '10', '1');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('11', '52000', '3000', '577736789', '1', '2');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('12', '25000', '3000', '899756789', '2', '3');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('13', '23000', '3000', '123456000', '3', '4');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('14', '26000', '3000', '128856789', '4', '5');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('15', '23000', '3000', '434346789', '5', '6');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('16', '28000', '3000', '999945553', '6', '7');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('17', '32000', '3000', '647456789', '7', '8');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('18', '43000', '3000', '335346474', '8', '9');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('19', '19000', '3000', '757546789', '9', '1');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('20', '53000', '3000', '464645689', '10', '2');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('21', '36000', '3000', '123453489', '1', '3');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('22', '25000', '3000', '575775754', '2', '4');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('23', '32000', '3000', '464565457', '3', '5');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('24', '22000', '3000', '436346465', '4', '6');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('25', '32000', '3000', '464565475', '5', '7');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('26', '22000', '3000', '466456456', '6', '8');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('27', '22000', '3000', '436644775', '7', '9');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('28', '24000', '3000', '235345344', '8', '1');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('29', '22000', '3000', '436345433', '9', '2');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('30', '27000', '3000', '575675857', '10', '4');
INSERT INTO Sales (sales_id, sales_amt, commission, vin_number, customer_id, salesperson_id) VALUES ('31', '22000', '3000', '575658684', '1', '5');

