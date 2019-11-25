# Frontend
## Arda Sayar - Basic User
### Persona
* Arda Sayar
* 23 years old
* Lives in İstanbul
* Graduated from Boğaziçi University, Department of Economics.
### Goals
* To read articles before investing in.
* To follow people known to be successful in the economy.
* To learn most recently used trading equipment.
* To chase economic events in a compact platform.
* To learn how to be a good trader before investing in.
### User Story
Arda is a new graduated economist at Accenture. In addition to his business, he is looking for a useful platform where he can quickly trade, track fluctuations for cryptocurrencies in the market and follow experienced economists to learn how to earn extra income by investing. He also wants to use his economy information which he learned at the university. He hears about trader's platform from his friends and starts to look up cryptocurrencies. His main goal is following successful investors then making his own investments for extra income. 
### Scenario
Arda enters the website for the first time and admires the design. He wants to have a quick look at the content, follow the experienced economists, but needs to create an account. Thanks to the easy-to-use homepage, he can go to the registration screen and be a member by entering the information one by one. When he enters the required information, he notices that the user type are basic and trading, but since he is new to the platform, he prefers to be the basic user first and registers in seconds. After the registration, click the login tab to go to the login screen. He tries to log in quickly by entering his email and password to see the content, but he notices that he entered the password incorrectly and tries again carefully. And he is now successfully logged in and redirected to the profile page. On the profile page he can see his avatar, portfolios and the articles he follows or likes.
###  Acceptance Criteria
* **1.1.1. Common User Requirements**
       * **1.1.1.1. Sign Up**

           * **1.1.1.1.1.** Users shall sign up by following below steps.
               * **1.1.1.1.1.1.** Users shall sign up by providing their e-mail address, password, name, surname and location.
                   * **1.1.1.1.1.1.1.** E-mail addresses shall be unique.
                   * **1.1.1.1.1.1.2.** User passwords shall be in the specified form.
                   * **1.1.1.1.1.1.3.** User location shall be specified via Google Maps.
               * **1.1.1.1.1.2.** Users shall verify their accounts by following steps in the mail sent to the user e-mail address.
           * **1.1.1.1.2.** Users shall sign up via their Google account.

       * **1.1.1.2. Sign In**

           * **1.1.1.2.1.** Users shall sign in by providing their e-mail address and password.
           * **1.1.1.2.2.** Users shall sign in via their Google account.

       * **1.1.1.3. Password Change**
          * **1.1.1.3.1.** Reset Password
              * **1.1.1.3.1.1.** Users shall be able to reset their password by requesting "Reset Password" operation at profile page.
              * **1.1.1.3.1.2.** Users should provide old password and new password they desire, when they want to reset their password
         
              * **1.1.1.3.2.2.** Users should provide e-mail address.

       * **1.1.1.4. Profile**
                 
           * **1.1.1.4.1.** Users shall have a profile either private or public.
               * **1.1.1.4.1.1.** Users with a private profile shall be followed in order to see the content of the private user.
           * **1.1.1.4.2.** Users shall have at least one **portfolio**.
               * **1.1.1.4.2.1.** Users shall be able to rename their portfolio.
               * **1.1.1.4.2.2.** Users shall be able to add any trading equipment to their portfolio.
           * **1.1.1.4.3.** Users each prediction success rate should be visible on their profile page.

       * **1.1.1.5. User actions**
           * **1.1.1.5.1.** Users shall be able to share their portfolio on their profile page.
           * **1.1.1.5.2.** Users shall be able to follow shared portfolios.
           * **1.1.1.5.3.** Users shall be able to chase economic **events** and filter those events by considering the significance level and country base.
           * **1.1.1.5.4.** Users shall have a "Profit/Loss" section that can show profit/loss amount in terms of currency they choose.
           * **1.1.1.5.5.** Users shall be able to share their ideas(predictions) on any trading equipment.
               * **1.1.1.5.5.1.** Users shall be able to comment about predictions made by other users.
           * **1.1.1.5.6.** Users shall be able to comment about any trading equipment.
           * **1.1.1.5.7.** Users shall be able to follow other users.
           * **1.1.1.5.8.** Users shall be able to send private messages to other users.
           * **1.1.1.5.9.** Users shall be able to set alerts for certain trading equipment.
               * **1.1.1.5.9.1.** Users shall be able to set alerts for above or below of specific value on the trading equipments.
               * **1.1.1.5.9.2.** Users shall be able to set alerts for increase or decrease of specific change on the trading equipment.
           * **1.1.1.5.10.** Users shall be able to see their search history.
           * **1.1.1.5.11.** Users shall be able to send private private message to other users.

   * **1.1.2. Basic Users**
       * **1.1.2.1.** Basic users shall be able to see their profit/loss amount in terms of the currency they choose by manually entering their investments.
   * **1.1.3. Trading Users**
       * **1.1.3.1.** Trading users should be able to see their profit/loss amount in terms of the currency they choose by both manually entering their investments and using the investments they made.
       * **1.1.3.2.** Trading users shall have "My Investment" section where they can invest in any trading equipment, make a buy order for a specified rate, and set stop/loss limits.
       * **1.1.3.3.** Trading users shall provide financial services corporation name and regarding IBAN number while signing up.
   * **1.1.4. Guests**
       * **1.1.4.1** Guests shall be able to view the price of trading equipment and read user comments about trading equipment.
       * **1.1.4.2.** Guests shall be able to search, which includes semantic searching, for users and trading equipment. 
   * **1.1.5. Administrators**
       * **1.1.5.1.** Admins shall be able to ban users for inconvenient behaviors.
       * **1.1.5.2.** Admins shall be able to delete inconvenient comments and articles.

### 1.2. System Requirements

   * **1.2.1. Transaction**

       * **1.2.1.1.** The system shall support transaction from users' banking account to its account balance.

   * **1.2.2. Notification**

       * **1.2.2.1.** The system shall be able to send notification to the user if there is a private message from other users.
       * **1.2.2.2.** The system shall be able to send notification to the user about following trading equipment.
       * **1.2.2.3.** The system shall be able to recommend articles and trading equipment to users based on their search history.

   * **1.2.3. Interface**

       * **1.2.3.1.** The system shall support Turkish characters.
       * **1.2.3.2.** System interface language shall be English.
* **1.2.4. Database**

       * **1.2.4.1.** The system shall store and update data for each user in the database:
           * **1.2.4.1.1.** Users' search history
           * **1.2.4.1.2.** Articles published by users and its comments
           * **1.2.4.1.3.** Alerts set by users
           * **1.2.4.1.4.** Investments made by Traders
           * **1.2.4.1.5.** Portfolios
           * **1.2.4.1.6.** Trading equipments and its comments
           * **1.2.4.1.7.** Events
           * **1.2.4.1.8.** Users' personal informations

 * **1.2.6. Search Mechanism**
      * **1.2.6.1.** The system shall support search with keywords.
          * **1.2.6.1.1.** The system shall support searching for users, trading equipments, and economic events.