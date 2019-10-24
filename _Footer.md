




The main aim of class RegistrationForm is to provide the user with a mechanism to insert all the information concerning its agency, in order to joint the foundraising scheme. Checks are performed on all the inserted data before allowing the insert, that is:


- The agency musn't already be enrolled with the same business name in the network.
- The entered information regarding the password, in fields _password_ and _confirm password_ of the form, must coincide. In return, the class will provide the user with a mechanism to insert the password without showing the single characters;
- The ZIP code, as for the specifi constraints given to attribute _cap_ in the scheme of table _Agenzia_, must be a numeric sequence.
- All fields must be filled before submitting the form.




# RegistrationForm
![Class RegistrationForm](https://github.com/guidogagl/LSMDB/blob/Amaryllis/Untitled%20Diagram.jpg)

Attributi privati 


- **nameAgency:JLabel**
- **address:JLabel**
- **ZIP: JLabel**
- **insertPassword:JLabel**
- **urlLogo:JLabel**
- **insertUrl:JLabel**
- **url:JTextField**
- **name_field:JTextField**
- **address_field:JTextField**
- **ZIP_field:JTextField**
- **url:JTextField**
- **urlLogo_field:JTextField**
- **password:JPasswordField**
- **confirm_password: JPasswordField**
- **submit: JButton**
- **discard: JButton**
- **interface:Interface**
- **deposito:DepositoDati**

Metodi pubblici

-  **public RegistrationForm()** - the constructors sets the events associated with the _submit_ and _discard_ buttons and delegates the setting of its view to its instance of class _Interface_. 
- **getaddress(void):JLabel**

# Interface

Metodi pubblici

- **Interface(RegistrationForm)** - overridden constructor as to set up the layout parameters of an instance of class _RegistrationForm_.

#DepositoDati

- **getAgency(String):Vector<String>** - is an overridden method to check whether the inserted agency is already in the system or not.
- **insertAgency(Vector<String>):void** - inserts a new agency in the network.
 
 




