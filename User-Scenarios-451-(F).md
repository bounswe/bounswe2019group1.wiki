# Frontend
## Arda Sayar - Basic User
### Persona
* Arda Sayar
* 23 years old
* Lives in İstanbul
* Graduated from Boğaziçi University, Department of Economics.
### Goals
* To read articles before investing in.
* To create article and annotate it.
* To follow people known to be successful in the economy according to prediction rate.
* To learn most recently used trading equipment.
* To chase economic events in a compact platform.
* To learn how to be a good trader before investing in.
* To check notifications about news.
### User Story
Arda is a new graduated economist at Accenture. In addition to his business, he is looking for a useful platform where he can quickly trade, track fluctuations for cryptocurrencies in the market and follow experienced economists to learn how to earn extra income by investing. He also wants to use his economy information which he learned at the university. He hears about trader's platform from his friends and starts to look up cryptocurrencies. His main goal is following successful investors then making his own investments for extra income. 
### Scenario
After logging in, he wants to edit his profile information from the settings tab and updates his address. Then he comes back to the profile page and tries to create an article and displays the article from the articles page. Meanwhile he realizes that someone else has commented on his article. He checks that users profile and reads his article and shares his comment on it.
###  Acceptance Criteria
### 1.1. User Requirements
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

       * **1.1.1.3. Reset Password**
          * **1.1.1.3.1.** Reset Password
              * **1.1.1.3.1.2.** Users should provide old password and new password they desire, when they want to reset their password
### 1.2. System Requirements

   * **1.2.1. Transaction**

       * **1.2.1.1.** The system shall support transaction from users' banking account to its account balance.
   * **1.2.3. Interface**

       * **1.2.3.1.** The system shall support Turkish characters.
       * **1.2.3.2.** System interface language shall be English.
   * **1.2.6. Search Mechanism**
      * **1.2.6.1.** The system shall support search with keywords.
          * **1.2.6.1.1.** The system shall support searching for users, trading equipments, and economic events.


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

* **1.2.5. Trading equipment**
       * **1.2.5.1.** The system shall support trading equipment as follow.
           * **1.2.5.1.1.** Trade Indices
             * **1.2.5.1.1.1.** DJI
             * **1.2.5.1.1.2.** IXIC
             * **1.2.5.1.1.3.** INX

           * **1.2.5.1.2.** Stocks
             * **1.2.5.1.2.1.** General Motors (GM)
             * **1.2.5.1.2.2.** Google (GOOG)
             * **1.2.5.1.2.3.** Apple (AAPL)

           * **1.2.5.1.3.** ETFs
             * **1.2.5.1.3.1.** SPDR S&P 500 (SPY) 
             * **1.2.5.1.3.2.** iShares Core S&P 500 (IVV)
             * **1.2.5.1.3.3.** Vanguard Total (VTI)

           * **1.2.5.1.4.** Commodities
             * **1.2.5.1.4.1.** Gold
             * **1.2.5.1.4.2.** Silver

           * **1.2.5.1.5.** Parities
               * **1.2.5.1.5.1.** System shall support most traded currencies.
               * **1.2.5.1.5.2.** System shall have exchange rates for existing currencies.
               * **1.2.5.1.5.3.** Examples :
                  * **1.2.5.1.5.3.1.** Pound
                  * **1.2.5.1.5.3.2.** Euro
                  * **1.2.5.1.5.3.3.** Turkish Lira

           * **1.2.5.1.6.** Cryptocurrencies
             * **1.2.5.1.6.1.** Bitcoin
             * **1.2.5.1.6.2.** Litecoin
             * **1.2.5.1.6.3.** Etherium

       * **1.2.5.2.** Each trading equipment should include many functionalities as follow.
           * **1.2.5.2.1.** The previous close
           * **1.2.5.2.2.** Percentage change with the previous close
           * **1.2.5.2.3.** Amount change with the previous close
           * **1.2.5.2.4.** Day’s range
           * **1.2.5.2.5.** Moving averages
   * **1.2.6. Search Mechanism**
      * **1.2.6.1.** The system shall support search with keywords.
          * **1.2.6.1.1.** The system shall support searching for users, trading equipments, and economic events.
          * **1.2.6.1.2.** The system shall support some semantic search mechanism to find semantically similar users and trading equipment based on the context information provided in the semantic tags.
          * **1.2.6.1.3.** The system shall enable the users to search for the other users in a specific location.