## Decentralized exchange for options trading of a new type
> An introductory paper to DoBETacceptBET, introduced before launch, which is maintained.

Options, at an early stage, were perceived as a radical development in finance, being the first example of trading promises / commitments for money. In the financial world, any commitment is worth the money. The main difficulty is how to guarantee their execution. With the arrival of stock exchanges, a controller / guarantor has appeared that controls the fulfillment by participants of their obligations. The higher the volume of options trading, the more reliable is the institution of guaranteed payments to all participants. Options have been transformed, and today - options pricing has a multidimensional nonlinearity.

Crypto currency options exist and are also exposed to the risk of "non-payment under existing obligations".
What DoBETacceptBET intends to provide is an option of a new kind, a changed stock option on its basis structure and with a guarantee of payments to its owner so that the conclusion of the contract occurs through a decentralized trading platform.

We do not try to change the financial system, which took many years, we want to supplement it. With the advent of blocking technology and the ability to write tokens with their own rules, everything has changed. We can offer traders an improved analogue of the existing reality. By introducing elements of simplifying obligations trade and decentralization, that is, simplifying the option itself and withdrawing the bidder from under a single central control. Closing the interests of players on each other on the principle "Nobody trusts anyone."
## Introduction to options and the existing concept
### History
500 years ago, when the first stock exchanges appeared, traders did not know anything about crypto-currencies. But they knew what stocks, bonds, futures, forwards, options were. They were professional traders and were able to speculate, hedge risks, conduct arbitrage transactions. Earned on everything. Access to exchange trades was available to people with wealth and knowledge about the principles of trade. These people always had a fundamental analysis of what they were trading in, then they came up with technical analysis.

And this went on until the last time.

The crypto-currency market changed a lot. Crypto-currencies have shown to people that you can buy assets without even analyzing them, which is behind this asset. The price was growing at all! Access to the market is open to everyone, regardless of knowledge of the trade and the amount of the deposit.
But, all when it ends!
After rapid growth, the market has come to a stable, as it should be the market, unpredictable state. The strategy "bought - it will still grow" has come to an end.
But, in this sea of crypto-currency assets, it turned out to involve a lot of people - crypto-currency traders. Which, like after a storm, who is on a ship, who is on a boat, who is on a log, and those who are on a beam in a moment were on a yacht! Nobody thought that the crypto currency could become cheaper even faster than rising.
In the market, the demand for professional traders starts to form. But, professional traders are besides knowledge, how to trade, and also the experience of trade, and here it is not important whether successful or not successful, the main long-term experience.
A boom in the cryptocurrency is only two years. Perennial traders have not yet had time to cultivate the cryptocurrency. But the enthusiasm did not go away, but on the contrary - everyone started to study trading.
And as a consequence, the market for crypto currency has a demand for derivatives in the form of futures and options to be able to speculate with the maximum leverage and / or hedge their positions.
The problem is that the trading of stock options requires exceptional professional qualities. The pricing of exchange options has a multidimensional nonlinearity (the "Greeks" of the first and second orders must be taken into account).
The presence of a variable variation margin, inconsistent Warranty and no guarantee of payment of profit, make trade in stock options for the Crypto-currency a real jeweler's art. And those who sell them can be compared with rope-walkers!
### Solution
We need a complete analog of the stock option, but,
* without a variation margin.
* With an understandable, unchanged Warranty.
* With maximum protection on the principle of "Nobody - does not trust anyone."

On the market, barrier options of a new type must be traded.

We propose to perceive the option not as a price in dollars or bitcoins for the right to demand fulfillment of the obligation to buy or sell the underlying asset, but as a ratio Ratio to which you must multiply the invested amount in the option to receive your profit after the option conditions are met.

Ratio trading raises options from Variation Margin.

The guarantee security for each participant is clear, for the buyer it is the amount for which he bought options, for the seller it is the amount that he guarantees to pay in the event of a positive outcome for the option buyer (amount * Ratio).

Carrying out clearing through a smart contract, we guarantee payment to all bidders. It is the guarantee of payments that is the key to the liquidity of our Trading platform.
Centralized software, the way is even a large option-crypto-exchange, can not guarantee payment to all participants, even with a guarantee fund.
## Barrier Options DoBETacceptBET
Barrier Options - are options, payments on which depend on the achievement of the price of the underlying asset that occurred during the existence of the option.

A barrier option is a contract that gives the buyer:
the right to demand from the seller an amount equal to the sum spent on the purchase of the option multiplied by the Ratio, provided:
* that at a certain date (date, expiration, expiration date)
* the price of the b / a will be higher - optionUP or lower - optionDOWN, prices (strike).
### Obligations and rights of the Buyer and the Seller of options
The buyer of the option, under the conditions of the option (favorable event for him), has the right to demand an amount in the amount of the amount spent multiplied by the ratio Ratio which was fixed at the time of the option purchase.
The buyer of the option, if the conditions of the option are not fulfilled (in case of NOT favorable outcome for the event), loses all the amount spent for the purchase of the option.

The seller of the option, in the event of the fulfillment of the conditions of the option (positive outcome for the Buyer), bears the obligation to pay to the Buyer an amount equal to the amount received by the Seller multiplied by the Ratio. In the event of non-fulfillment of the conditions of the option (a negative outcome for the Buyer), the Seller receives the amount that the buyer has spent.

> If you are sure that by the end of the year - on the 28/12/2018 (expiration date) BTCUSD will grow to $ 10,000 (strike), then you buy Option UP. Each time you see the Ratio of the option on the option desk(the table in which all the strikes, expiration dates and odds on them are collected), you should understand that by buying options for a sum of 1000 DCA with Ratio = 3.5, you have the right require an amount of 3500DCA if the conditions of the barrier option are met.
More information about the expiration date.

The expiration date is the day when the option conditions are fixed.
Either the buyer of the option receives the amount spent on the purchase multiplied by the Ratio(if the price of the b / a closed above the strike price when buying the optionUP, or below the strike price optionDOWN), or the option buyer does not have the right to demand anything (the option burns out).

This is the most important and important feature of barrier options DoBETacceptBET.
Every day, while BTCUSD stands still, the Ratio increases at the edges. And the closer to the expiration date, the higher the Ratio.

Options are traded with weekly, monthly, annual and more expiration dates.

Each date is selected based on the dates set on the Deribit options exchange (Every Friday 08.00 UTC).

Monthly options are expired every third Friday of the month after closing.

In that week, when monthly options are expired, there are no weekly options. Weekly options are more volatile and more difficult to trade.
### What is the difference between option UP and DOWN.
Each buyer option UP has the right to demand from the seller, under the conditions of the option, the amount equal to the one that spent multiplied by the Ratio. Buyers option UP expect that the price for BTCUSD will go up.
![option](https://user-images.githubusercontent.com/36295395/45357194-34e34480-b5ce-11e8-875c-560843201b68.jpg)

> Let's take our example with BTCUSD. Now the price is $ 6500. We buy the option UP for a sum of 1000 DCA, with a strike price of $ 10,000, Ratio = 3.5 and expiration on December 28, 2018.

If the price at the time of expiration is $ 11,000, then the seller of the option will have to pay the amount in the amount of coins received by him 1000 DCA multiplied by a Ratio of 3.5. The profit will be 3500-1000 = 2500DCA minus the commission of the exchange.

In reality, if the goal is only speculative rather than long-term holding of options, then simply sell the option UP immediately with a profit, without expiration procedure. Option DOWN works exactly the opposite.
Buyers option DOWN expects that the price for BTCUSD will go down.

For example, if we think that the price for BTCUSD will be 28.12.2018. below, we buy the option DOWN at 1000 DCA with a strike of $ 5000 with a Ratio of 3.7, at the current $ 6,500, and the price fell to $ 4,500 a month before the expiration.
If we wait for expiration, we will receive a profit of 1000 * 3.7-1000 = 2700 DCA minus the commission of the exchange.
Although, like in the past case, it's faster and easier to just sell the option DOWN with a lower Ratio and if the option conditions are fulfilled, make a profit without expending it (you will be paid the difference between the Ratio multiplied by the amount invested by you).

### Basic concepts and calculation formulas
Option UP is the type of the Option, payment of which depends on the price reaching the underlying asset that occurred during the existence of the option. The option takes effect when the price rises to the specified level. The Option holder is entitled to demand payment of the amount in DCA tokens in the amount of the amount in DCA paid for the option multiplied by ratio;
 
Option DOWN is a type of Option in which the payoff depends on the price of the underlying asset during the lifetime of the option. The option comes into effect when the price falls to the specified level the Option Holder is entitled to demand payment of the amount in DCA tokens in the amount of the amount in DCA paid for the option multiplied by the ratio; 
Determination of Probabilities-probability that the price will be 
* above the strike price, P(UP) 
* below the strike price - P(DOWN) 

## P(UP) + P(DOWN) = 1
Strike price is the price of the underlying asset at which the Option becomes effective.
Features Of Options 
* In-the-Money options-Money Option (ITM) 
* At-the-money (ATM) options) 
* Out-of-the-Money Out-of-the-Money (OTM) options
### In-the-Money Option (ITM) - options that can be expired at a profit.
These are called because the strike price is lower for Option UP (Option UP price = current price-strike price) and higher for Option DOWN (price Option DOWN = strike price-current price). Options on money 
### At-the-money (ATM) - the current price for the underlying asset (b / a), is next to the strike. At the time of expiration, the buyer of the option will lose the amount that he paid. The strike price and the current price of the underlying asset are the same, but you can buy Option UP / DOWN in the hope of changing the price of the b / a, with an increased Ratio.
### Options out of money Out-of-the-Money (OTM) - which can not be expired with a profit.
The so-called because the strike price is higher for Option UP and lower for Option DOWN. At the time of expiration, the buyer of the option will lose the amount that he paid. If at the moment the price of the b / a is lower (for Option UP) of the current strike price, then you are hoping for a sharp increase, you are paying an amount with an increased Ratio coefficient for this hope, in case of an increase in the b / a you can get an increased profit.
### Ratio reflects the inverse ratio of the probability of an event. The settlement value determined by the Exchange on the basis of the price and volatility of the b / a Option during the Trades. The procedure for calculating the Ratio Ratio is approved by the Fund DoBETacceptBET and published on the DoBETacceptBEt website;

Pricing of Ratio according to Black-Scholes Model (OPM)
1.Implying the volatility of the bid (implied volatility of the underlying asset of the option, for the relevant bid) is determined based on the bid price in accordance with the black-Scholes model for European options in pairs with a zero interest rate, taking into account the assumption that the movement of prices in the market of the underlying asset is determined by a stochastic process based on the normal distribution function N(x) with
![formula](https://user-images.githubusercontent.com/36295395/45357913-7ffe5700-b5d0-11e8-86eb-d81c775bb8db.jpg)

The price of the basic asset of the option is determined as of the current time t by translating the price from third-party services or crypto-exchange.

2. Delta coefficients are calculated by options on the basis of theoretical volatility using the following formulas:
![formula2](https://user-images.githubusercontent.com/36295395/45358679-dbc9df80-b5d2-11e8-9a0d-69b0b8fffd3b.jpg)

Zero interest rate is always used to calculate this coefficient. For purposes of calculating the ratio "Delta", the formula for the calculation of Delta for options to purchase (Dc).

3. Ratio Formula Ratio - Ratio = 1 / Delta

The option Board consists of strikes closest to the price of the underlying asset.
![desk1](https://user-images.githubusercontent.com/36295395/45358783-3bc08600-b5d3-11e8-9c21-b960cf10df96.jpg)

> Situation: At the current BTC/USD price of $ 6741 and the expiration date of April 1, 2018, the Participant made a bet that the BTC/USD price will be above $8000 through the purchase of the up Option. The participant spent 100 coins and plan to get 100*3,27 (ratio UP)
![chat1](https://user-images.githubusercontent.com/36295395/45361120-0ec3a180-b5da-11e8-8686-2a94914cfbfb.jpg)

> If 1 April 2018g. the price will not go up to $ 8000 the Participant's loss is the bet of 100 coins, but if the price is above $8000, the Participant will receive a profit of 227 coins (=+327-100)
## THE RULE OF PARITY
N(U)*K(U) - N(D)*K(D)=0
 
N(D)=N(U)*K(U)/K(D)

If you buy Option UP in the amount of N(U) with the coefficient K(U) strike S and sell Option DOWN in the amount of N(D) in the amount of K (D) strike s, the position will be neutral.
* N(D) - number of Option DOWN
* K(D) - DOWN ratio
* N(U) - is the amount UP Option
* K(U) - is the coefficient UP
Evidence:
Buy Option UP with a factor of 3.27 in the amount of 100pcs. Calculate how much you need to sell Option DOWN with a coefficient of 1.44 to position was absolutely neutral. 
N(D) = 100 * 3.27/1.44 = 227 pieces
Checking on the chart
Position Profit / Loss on sold Option DOWN is absolutely identical to the purchased Option UP, in the sum they will give a completely neutral position. Identity is true.

Use of the parity Rule by bidders
The parity rule allows arbitrators to make a profit regardless of the outcome of events. Arbitration fills the market with liquidity. Thanks to the arbitrators, any participant will be able to enter the market, " giving the prize to the market"
## Optional calculator
Optional calculator is available at [https://doption.ru/](https://doption.ru/).

The service is designed to build portfolios consisting of combinations OF up and DOWN options and calculation of profit or loss of the built portfolio, which is especially important, for example, to open hedging positions. First you need to select the "Portfolio" icon, add a portfolio by entering your own name and click " Finish»

![option_calc1](https://user-images.githubusercontent.com/36295395/45361460-e5574580-b5da-11e8-9b89-3314d83a04f9.jpg)

Further, select to the portfolio necessary options, clicking on the "+" bottom of the bookmarks UP/DOWN. Choice of the options can be carried out by sequentially selecting the desired.

Choice of the options can be carried out by sequentially selecting the desired.

![option_calc2](https://user-images.githubusercontent.com/36295395/45361518-16377a80-b5db-11e8-8bb8-326f08ebec57.jpg)

* Expiration date
* Position (UP/DOWN)
* Strike
* Type (BUY/SELL)
* Number
The Ratio field is filled in automatically. If to insert its value the Ratio field, the calculations will use the Ratio option of the user. It is possible to add any number of new portfolios and positions in them, as well as to delete both individual components and portfolios as a whole. In addition, portfolios can be minimized and expanded. In the future you will be able to save portfolios, open saved, print them, as well as set the data refresh period and refresh the data manually. Schedules for the portfolio are based on the expiration time. You can now compare the portfolios for one underlying asset and to plot graphs in DCA.
### Option strategies trading on the platform DoBETAcceptBET.
The advantage of options is restricted loss. Lack of options is limited profit. The main use of Options is hedging of linear positions.
### 1. Hedging line items. 
Situation: The trader bought a BTC/USD pair for the price of $ 7000 on the crypto currency. The trader bought Option DOWN with a strike 6000.

![btc1](https://user-images.githubusercontent.com/36295395/45361769-b8eff900-b5db-11e8-8012-bb865e9df5bb.jpg)

Development of strategies before start of trading on the platform is available at [https://doption.ru/#](https://doption.ru/#)

The profitable area of the Trader is Above $ 7000. The loss zone is anything below $ 7000. By purchasing Option DOWN the participant is insured against falling in the part of the amount of winnings that he will pay the one who took his bet.
took his bet. When the BTC/USD price increases, the loss on the option position is limited by the amount of the bet that the participant spent on buying the option.

### Option position with limited risks
The trader buys UP Option with the strike price of 9000 with odds of 4.40 for 2000 DCA

![btc2_4 4](https://user-images.githubusercontent.com/36295395/45361840-e6d53d80-b5db-11e8-8a1a-65124f05b940.jpg)

Development of strategies before start of trading on the platform is available at [https://doption.ru/#](https://doption.ru/#)

The trader sells the Option with a strike price of 10000 UP with the ratio of 7.90 for 1000 DCA

![btc2_4 4_7 9](https://user-images.githubusercontent.com/36295395/45361877-079d9300-b5dc-11e8-8645-3f0d90f117b4.jpg)

Development of strategies before start of trading on the platform is available at [https://doption.ru/#](https://doption.ru/#)

If the price at the time of expiration is:
* below 000 the Trader has a loss 1000 DCA
* between 000 - 0000 the Trader has profit 7800 DCA
* more than $ 10000 the Trader has a loss 100 DCA
Collateral for this construction is 1000 DCA
### Buying a straddle
The trader buys Option UP with a strike near the price of the underlying asset, $9000 with a ratio of 4.4 in the amount of 1000DCA.

Buys a DOWN Option with a strike of $6,000 with a coefficient of 4.54 in quantities of 1,000 DCA

![btc2_4 54](https://user-images.githubusercontent.com/36295395/45361918-28fe7f00-b5dc-11e8-8351-d8e28a39d5be.jpg)

Development of the strategies before start of trading on the platform is available at [https://doption.ru/](https://doption.ru/)

If the price at the moment of expiration is:
* below $ 6000 the trader gains 2540 DCA
* between $ 6000-000 the Trader has a loss of 2000 DCA
* more than 000 the Trader has profit 2400 DCA
Collateral for this construction is 2000 DCA
### Classification of bidders.
### 1. Speculators with options.
You can buy an option at a high ratio and sell the option at a lower one. Then, if the event occurs, you will get the difference between the coefficients. For more information click here.
### 2. Traders are hedgers.
Any participant can use the option purchase to insure his position open on the crypto exchange. For more information click here.
### 3. Arbitration
These are the participants who are looking for inconsistencies in the applications of other participants. And instantly smooth out these discrepancies, receiving instant profit with minimal risks. More details are described here for purchase. And for sale
### Exotic using service.
1. Hedging sold puts on the trading platform Deribit*.
More information in the chapter "Links".
2. Insure loans issued in the crypto currency**.
The lending market in the crypt is growing, but the lack of insurance is holding back. The trading platform will solve this problem. More information in the chapter "Links"
3. Insurance of betting***
You can insure the bookmaker's bet made by Outer bookmakers. More information in the chapter "Links".
4. Insurance profitability on mining ****
The profitability of the mining is very variable and difficult to calculate. We can make a board of options and allow participants to insure their risks themselves. More information in the chapter "Links".
5. Investors in crypto funds can insure their risks*****.
Any contributor to the crypto fund wants to receive a guaranteed income on the deposit and he can insure himself through the trading platform. More information in the chapter "Links".
## Trading platform
The trading platform is a web-application. Mutual settlements for all operations are carried out by a smart contract. The human factor for payment of obligations is absolutely excluded. We use a dynamic system for changing the Ratio coefficient, which depends on the volatility of the b / a and the time until the end of the event. Trading platform does not take commission for input and output of funds, which does not impose unreasonable expenses on Traders. The commission is imposed only on the participants who have made a profit. The commission fee is floating and is declared separately on the site. There is an end-to-end delivery of DCA tokens (200,000,000), which are intended for distribution to users and within the Trading Platform continuously. It is not expected that DCA will be 0000canceled on the Ethereum block, and therefore coins will act mainly as a reusable "trading platform currency." The goal is to create an internal economy within the framework of the Trade Platform, according to which the DCA will be an integral part of this ecosystem. DCA will constantly circulate within the Trade Ecosystem and Trading Platform, moving from one user to another as a means of securing obligations to fulfill the roles important to the operation of the Trading Platform.
## Key Functions and Objectives of the Trading Platform
### 1.DCA is used as a transaction for the purchase and sale of options.
Users can purchase DCA directly from the exchange terminal via ETH exchange without leaving the trading platform. The exchange terminal provides security, versatility and ease of use. The participant can easily change the user settings.
### 2. Structure of the trading platform:
The platform consists of two components
Clearing Center. Data processing center. The clearing center receives and processes the data received from the user's terminal (s).
Terminal for users. The terminal accepts data entered by the participants and sends it to the clearing center. Receives data from the clearing center and passes it to users.
### 3. Brokerage on the platform
FundDoBETacceptBET offers the possibility of cooperation with traders within the framework of broker relations on a mutually beneficial basis. FundDoBETacceptBET we provide the terminal to all willing users (brokers) satisfying the following conditions: the presence of the amount of DCA on the user's account is not less than the amount established by FundDoBETacceptBET.
### a) Accounting for brokers
The identification number of the broker is the number of the Ethereum purse, on which DCA coins are listed.
### b) Brokerage Terms and Conditions
The broker's terminal has its own administration system. Custom settings relate to setting the level of the commission (with a win, with a loss of participants or a commission from each transaction). Connection of robotized programs for arbitration operations, market-making programs. Autosearch.
### c) Submission of applications with preconditions
* Stop with a related bid;
* Take-profit;
* Stop the execution of the application ;;
* Take-profit on execution;
* Take-profit and stop-limit;
* Take-profit and stop-limit on the execution of the application.
### d) Platform Commission
By default, the terminal includes a platform commission, in the amount set by FundDoBETacceptBET
### e) Referral brokers program
A system of referrals is built into the broker's terminal. Allows the broker to attract referrals by setting a percentage of the reward and / or additional conditions. The broker himself chooses referrals and working conditions with them.
### g) Analytics
The platform broadcasts the latest news and educational channels. Users can connect and disconnect news and educational channels.
### h) Chat
The platform is not supposed to have chat!
### i) Support
Support on the platform works around the clock. Your request is sent to the mail support@dobet.info and sent to all employees who are interested in resolving the issue. In the next version of the platform, we will write the solution of the issues through the creation of a ticker issue.
### j) API.
In the next version of the platform, all the tools traded on the platform will be prescribed the API (application programming interface, application programming interface). Any participant will be able to write applications through the API, interacting with data from the platform.
### k) The responsibility of the parties to the brokerage;
FundDoBETacceptBET is not responsible for the actions of the broker. The broker is not responsible for the actions of FundDoBETacceptBET.
### Participants of the trading platform have advantages:
* guarantees of payment of a prize are provided by the rules prescribed in the smart contract and are protected from attempts to manipulate settlement terms from any of the participants, as well as third parties
* all transactions are carried out exclusively in the crypto currency, which allows you to limit the impact of any national or international legislation on the activities of bidders
* the ability to enter and display any amount
* the ability to conduct your own analytics based on the accumulated data of the trading system for the forthcoming event, apply financial, exchange and mathematical analysis tools to assess the risk of making decisions
* To insure their open positions on crypto-exchange exchanges without having a professional financial education
* A participant can act as an insurance company, accepting a premium for the risk taken.
## Technical aspects of the Trading Platform
Formation of an application on DoBETacceptBET platform
Procedure for filing, registration and processing of applications for transactions
Submission to the Trading system of applications for transactions is carried out by introducing the relevant Applications in the trading platform DoBETacceptBET. Applications are submitted through the web application in the browser during the Auction. Two Active requests are considered counter (one Active request is counter to the other Active request) if the following conditions are met for them at the same time:
•	both Active applications are filed under the Option contract with the same code
•	one Active application is an application to purchase, and the other Active application is an application form for sale
•	Ratio of Active purchase requisition is greater than or equal to ratio of Active sales requisition
The best Active order for purchase is considered Active order on the purchase requisition that contains the smallest Ratio, and in the presence of several such Active orders announced earlier.
The best Active sales order requisition is considered to be the Active sales requisition that contains the highest Ratio, and if there are multiple Active order requisitions, the one declared earlier.
The application submitted to the Trading system must contain an indication of the category:
•	limited Application - an Application that provides for a transaction with Ratio specified in the Application, or for the best ratio and allows partial execution. The non-executed part of the Order remains in the queue as a separate Active order with preservation of time parameters of its initial statement in the queue of Active orders
•	market Entry, allowing partial execution, - an Application that is executed at the time of announcement by Ratio specified in the Application, or by a better ratio in the volume of the Application (if the volume of the Application is less than or equal to the total volume of counter-Active applications with ratio Ratio Ratio is not worse than ratio specified in the Application) or in the volume of these Active applications (if the volume of the Application exceeds the volume of these Active applications). The outstanding part of the Order is immediately deleted by the trading platform
The bid submitted by the bidder to the Trading platform must contain the following information:

Application for conclusion of Option contracts:
* Identifier of the bidder
* code (designation) of the option contract (in case of submitting purchase Requisitions or orders for the sale)
* offer type (buy or sell)
* Ratio
* volume of DCA tokens for the conclusion of Option contracts (the volume of the offer).

The offers for the conclusion of Option contracts contained in the application for the conclusion of Option contracts are considered to be sent on the terms of this Application, the Specification of this Option contract.
Offers contained in Applications are considered to be directed on the condition that the withdrawal of an Active application means the simultaneous withdrawal of all offers contained therein.
Trading platform provides the fixation of all the information received from bidders of the Bids (hereinafter – register of transactions). The register of transactions is formed in electronic form after the end of trading. The register of transaction contains the following information:
* the unique code of the Application
* date and time Of application registration
* Application status (registered, not registered)
* the reason for the refusal of registration of the Application in the Registry of applications
* other information that the Trading platform reflects when fixing the Application

At the request of a trading Participant, the Exchange shall provide to such trading Participant an extract from the register of transactions sent to the Trading system by this trading participant in the manner and terms specified by the requirements of Fund DoBETacceptBET.
Received Applications are registered by the Trading platform In the register of applications (considered to be announced).Filed order is not registered Trading platform in the orders Register if the token balance of the DCA is insufficient for the conclusion of the option contract.

The register of the applications contains the following information:
* the Application ID number
* the unique code of the Application in the register of transactions
* Option contract code (designation)
* ID of the bidder
* terms and conditions of the Application, including the amount of Option contracts for which the Application is declared
* date and time of Application registration
* date and time of execution (withdrawal, cancellation (removal)) of the Application
* result of the announcement of the Application (execution, partially executed, executed, revoked, canceled (deleted), etc.)
* reason for cancellation

The bidder may submit new Bids, withdraw and modify previously announced Active bids during the Bidding process. Changes to the previously announced Application shall be considered as withdrawal of the previously announced Application and submission of a new Application.
The trading platform provides trading Participants with the opportunity to withdraw Active orders before the resumption of Trading in case Of trading suspension.


















