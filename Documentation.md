## AWS Lex

There is four key concepts on AWS Lex:
 - Intents: An execution in response of a user natural language input
 - Utterances: Spoken or typed words that call an `Intent`
 - Slots: are input data needed to enforce an `Intent`
 - Fulfillment: Mechanism for the fulfillment of your `Intent`

### MountBot Intents
There was built some `Intents` in this application.
 
 - Welcome
 - Finally
 - MountComputer
 - RecommendNotebook
 - BuySeparateProducts
 - LinkProduct

Each one leads to interactions with the user to ask things like what type of profile he/she has what computer pieces does he/she want. The following phrases are entries that we use to power the AWS Lex natural language comprehension engine.
  
 - hi
 - hello
 - Good Morning
 
 - bye
 - goodbye
 - I do not need anything else
 - not need anything

 - I want to buy a ​{Product}​
 - I want a {Product}
 - Buy a {Product}
 - Do you have a {Product}
  
 - send me complete computer options
 - send me a complete computer
 - complete computer suggestion
 - I would like a notebook
  
 - I want to set up the computer
 - I wish to set up the computer
 - I would like a set up the computer
 - show me how to set up my computer

Below are the possible paths a user can take during an interaction with the chatbot.

<img src="./assets/compact.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px;" />



## Bot Examples

![](./assets/mountBot.gif)

![](./assets/searchBot.gif)


## Monthly cost table
<table>
  <thead>
    <tr>
      <th>Amazon Service</th>
      <th>Free Plan</th>
      <th>Estimated by user access</th>
      <th>Free User Limit</th>
      <th>Unit cost</th>
      <th>Cost of 1k users/month</th>
      <th>Cost of 50k users/month</th>
      <th>Cost of 100k users/month</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Lex</td>
      <td>10k text requisitions per month*</td>
      <td>10 requisitions</td>
      <td>1.000</td>
      <td>0,00075 USD</td>
      <td>7,50 USD</td>
      <td>375,00 USD</td>
      <td>750,00 USD</td>
    </tr>
    <tr>
      <td>Lex</td>
      <td>10k voice requisitions per month*</td>
      <td>10 requisitions</td>
      <td>500</td>
      <td>0,004 USD</td>
      <td>40,00 USD</td>
      <td>2.000,00 USD</td>
      <td>4.000,00 USD</td>
    </tr>
    <tr>
      <td>Amazon Polly</td>
      <td>5M characters per month*</td>
      <td>300 characters</td>
      <td>16.664</td>
      <td>4 USD per million of characters</td>
      <td>4,00 USD</td>
      <td>60,00 USD</td>
      <td>120,00 USD</td>
    </tr>
    <tr>
      <td>Lambda</td>
      <td>1M requisitions per month</td>
      <td>10 requisitions</td>
      <td>100.000</td>
      <td>0,00000020 USD</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <td>Lambda</td>
      <td>400k seconds of CPU Usage per month</td>
      <td>1 second</td>
      <td>400.000</td>
      <td>0,0000002083 USD per 100ms (128MB)</td>
      <td>0</td>
      <td>0</td>
      <td>0</td>
    </tr>
    <tr>
      <td>Key Management Service</td>
      <td>20k requisitions per month</td>
      <td>1</td>
      <td>20.000</td>
      <td>0,000003 USD</td>
      <td>0</td>
      <td>0,15 USD</td>
      <td>0,30 USD</td>
    </tr>
    <tr>
      <td>Cognito</td>
      <td>50k MAUS per month</td>
      <td>1</td>
      <td>50.000</td>
      <td>0,0055 USD</td>
      <td>0</td>
      <td>0</td>
      <td>550,00 USD</td>
    </tr>
    <tr>
      <td>Cloud Front</td>
      <td>2M requisitions per month*</td>
      <td>10 requisitions</td>
      <td>200.000</td>
      <td>0,01 USD</td>
      <td>100,00 USD</td>
      <td>500,00 USD</td>
      <td>1.000,00 USD</td>
    </tr>
    <tr>
      <td>Cloud Formation</td>
      <td>1k requisitions per month</td>
      <td>10 requisitions</td>
      <td>100</td>
      <td>0,0009 USD</td>
      <td>9,00 USD</td>
      <td>450,00 USD</td>
      <td>900,00 USD</td>
    </tr>
    <tr>
      <td>Amazon S3</td>
      <td>5GB*</td>
      <td>-</td>
      <td>-</td>
      <td>0,0023 USD/GB</td>
      <td>0,0023 USD</td>
      <td>0,115 USD</td>
      <td>0,23 USD</td>
    </tr>
    <tr>
      <th colspan="5">Voice Total</th>
      <td>153,00 USD</td>
      <td>3.310,26 USD</td>
      <td>6.570,53 USD</td>
    </tr>
    <tr>
      <th colspan="5">Chat Total</th>
      <td>116,50 USD</td>
      <td>1.325,26 USD</td>
      <td>3.200,53 USD</td>
    </tr>
  </tbody>
</table>


*For the first year of usage

## Solution Architecture

<img src="./assets/architectureOverview.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px;" />

<img src="./assets/architectureOverview.png"
     alt="Markdown Monster icon"
     style="float: left; margin-right: 10px;" />

## VTEX APIs

VTEX offers several [apis](https://developers.vtex.com/reference/get-to-know-vtex-apis) for integration with its virtual stores. To establish a connection with our computer store the **MountBot** has some AWS Lambda that calls the VTEX Search API.