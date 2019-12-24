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
After logging in, he wants to edit his profile information from the settings tab and updates his info. Then he comes back to the profile page and tries to read an article and displays the article from the articles page. He realizes that some articles has annotations, so he wants to add annotation the article that he reads. He succesfully created an annotation for a text then he tries to add one more annotation for the image of article. He views successfully generated anotations. He likes the article so he makes a request to go to the author's profile and follows it. After that he wants to check him notifications. He wants to make transaction but he has no money at his wallet. Therefore he goes to wallet page and add $50 to his total balance. Now, he can make the transaction so he goes to the market page. From that market page, click the link to see the try/usd details and buy. He thinks that it will increase and predict positively. Then he bought the Turkish lira worth 10 dollars. In order to check last transaction, he goes to wallet page and he saw the change in his total money. 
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

   * **1.2.6. Search Mechanism**
      * **1.2.6.1.** The system shall support search with keywords.
          * **1.2.6.1.1.** The system shall support searching for users, trading equipments, and economic events.
          * **1.2.6.1.2.** The system shall support some semantic search mechanism to find semantically similar users and trading equipment based on the context information provided in the semantic tags.
          * **1.2.6.1.3.** The system shall enable the users to search for the other users in a specific location.
### 2.2. Annotations
   * **2.2.1.** Annotations shall be congruent with the specifications of The W3C Web Annotation Data Model.
   * **2.2.2.** The platform shall follow W3C Web Annotation Protocol so that the contents (e.g., graph, figure, comment) can be annotated by users.