# Pure-X SDK Documentation

This is the official documentation for the purexsdk. This SDK provides a set of methods to interact with the PureDex API.

## Installation

```bash
npm install --save purexsdk
```

## Initialization

Before using the SDK, you need to initialize it with the API URL and access key.

```javascript
const purexsdk = require('purexsdk');

purexsdk.init('https://myurl.io', 'your_access_key');
```

## Methods

### listBaseAssetsProposal(proposed_assets_arr)

This method is used to propose a list of base assets.

```javascript
let proposed_assets_arr = [[{
            "symbol": "ETH",
            "longName": "Ethereum",
            "precision": 8,
            "blockchains": [{
                "name": "Ethereum",
                "asset_addr": "0x0000000000000000000000000000000000000000"
            }]
},
{
            "symbol": "BTC",
            "longName": "Bitcoin",
            "precision": 8,
            "blockchains": [{
                "name": "Bitcoin",
                "asset_addr": "0x0"
            }]
},
{
            "symbol": "USDT",
            "longName": "USDT",
            "precision": 8,
            "blockchains": [{
                "name": "Ethereum",
                "asset_addr": "0xb999ac82d2dfa2a0d4640b8a24aa437ed6066598"
            }]
}
// More assets
]

let response = await purexsdk.listBaseAssetsProposal(proposed_assets_arr);
```

### getBaseAssetsProposal()

This method is used to get the list of proposed base assets.

```javascript
let response = await purexsdk.getBaseAssetsProposal();
```

### getBaseAssets()

This method is used to get the list of base assets.

```javascript
let response = await purexsdk.getBaseAssets();
```

### getPairs()

This method is used to get the list of pairs.

```javascript
let response = await purexsdk.getPairs();
```

### listPairsProposal(proposed_pairs_arr)

This method is used to propose a list of pairs.

```javascript
let proposed_pairs_arr = [{          
    "baseAsset": "ETH",     
    "quoteAsset": "BTC",
    "orderTypes":
    [
        "LIMIT",
        "MARKET",
        "STOP-LIMIT",
        "STOP-MARKET"
    ],
    "mode": "SPOT",
    "maxMargin": "2" 
},
{          
    "baseAsset": "ETH",     
    "quoteAsset": "USDT",
    "orderTypes":
    [
        "LIMIT",
        "MARKET",
        "STOP-LIMIT",
        "STOP-MARKET"
    ],
    "mode": "SPOT",
    "maxMargin": "2" 
},
{          
    "baseAsset": "BTC",     
    "quoteAsset": "USDT",
    "orderTypes":
    [
        "LIMIT",
        "MARKET",
        "STOP-LIMIT",
        "STOP-MARKET"
    ],
    "mode": "SPOT",
    "maxMargin": "2"  
}
// More pairs
];

let response = await purexsdk.listPairsProposal(proposed_pairs_arr);
```

### getPairsProposal()

This method is used to get the list of proposed pairs.

```javascript
let response = await purexsdk.getPairsProposal();
```

### voteForBaseAssetsProposal(hash, vote)

This method is used to vote for a base assets proposal.

```javascript
let response = await purexsdk.voteForBaseAssetsProposal('proposal_hash', true);
```

### voteForPairsProposal(hash, vote)

This method is used to vote for a pairs proposal.

```javascript
let response = await purexsdk.voteForPairsProposal('proposal_hash', true);
```

### deposit2bridge(asset, amount, network)

This method is used to deposit to the bridge.

```javascript
let response = await purexsdk.deposit2bridge('ETH', '1.0', 'Ethereum');
```

### bridge2wdr(asset, amount, network)

This method is used to withdraw from the bridge.

```javascript
let response = await purexsdk.bridge2wdr('ETH', '1.0', 'Ethereum');
```

### getUserData(from, to)

This method is used to get user data.

```javascript
let response = await purexsdk.getUserData('0', '15');
```

### getOwnUserData()

This method is used to get the data of the current user.

```javascript
let response = await purexsdk.getOwnUserData();
```

### getUserEthereumWalletBalance(asset)

This method is used to get the balance of the user's Ethereum wallet.

```javascript
let response = await purexsdk.getUserEthereumWalletBalance('ETH');
```

### postOrder(id, pair, price, stop_price, qty, timeInForce, type, side)

This method is used to post an order.

```javascript
let response = await purexsdk.postOrder('order_id', 'ETH/BTC', '0.03', '0.02', '1.0', 'GTC', 'LIMIT', 'BUY');
```

### postOrders(ordersArr)

This method is used to post multiple orders.

```javascript
let ordersArr = [
  {
    'id': 'order_id',
    'pair': 'ETH/BTC',
    'price': '0.03',
    'stop_price': '0.02',
    'qty': '1.0',
    'timeInForce': 'GTC',
    'type': 'LIMIT',
    'side': 'BUY'
  },
  // More orders...
];

let response = await purexsdk.postOrders(ordersArr);
```

### cancelOrder(id)

This method is used to cancel an order.

```javascript
let response = await purexsdk.cancelOrder('order_id');
```

### cancelOrders(idArr)

This method is used to cancel multiple orders.

```javascript
let idArr = ['order_id1', 'order_id2'];

let response = await purexsdk.cancelOrders(idArr);
```

## Error Handling

All methods return a promise that resolves to the response data from the API. If an error occurs during the request, the promise will resolve to an object with an `error` property containing the error message.

```javascript
let response = await purexsdk.getBaseAssets();

if (response.error) {
  console.error('An error occurred:', response.error);
} else {
  console.log('Response data:', response);
}
```

## Note

All methods are asynchronous and should be used with `await` or `.then()`.


**You:**

please generate documentation in markdown format for SDK (node.js), cover all methods with examples, see SDK code:
const axios = require('axios');


class purexsdk{
  static url;
  static access_key;
  
  static init(url, access_key){
    if (!url || !access_key){
      console.log('url &amp; access_key required at purexsdk constructor')
      process.exit(0);
    }
    purexsdk.url = url;
    purexsdk.access_key = access_key;
  }


  // proposed_assets_arr example:
  //  [
  //     {
  //       'symbol': 'ETH',
  //       'longName': 'Ethereum',
  //       'precision': 8,
  //       'blockchains': [
  //         {
  //           'name': 'Ethereum',
  //           'asset_addr': '0x0000000000000000000000000000000000000000'
  //         }
  //       ]
  //     },
  //     {
  //       'symbol': 'BTC',
  //       'longName': 'Bitcoin',
  //       'precision': 8,
  //       'blockchains': [
  //         {
  //           'name': 'Bitcoin',
  //           'asset_addr': '0x0'
  //         }
  //       ]
  //     },
  //     {
  //       'symbol': 'USDT',
  //       'longName': 'USDT',
  //       'precision': 8,
  //       'blockchains': [
  //         {
  //           'name': 'Ethereum',
  //           'asset_addr': '0xb999ac82d2dfa2a0d4640b8a24aa437ed6066598'
  //         }
  //       ]
  //     }
  //   ]

  static async listBaseAssetsProposal(proposed_assets_arr){
    try {
      let data = {
               action_type: "LIST_BASE_ASSETS_PROPOSAL",
                 action_data : proposed_assets_arr
              };
     
     // return {data:data};

      const response = await axios.post(purexsdk.url+'/validator_action',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async getBaseAssetsProposal(){
    try {
      

      const response = await axios.get(purexsdk.url+'/base-assets-proposal',
              {}, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async getBaseAssets(){
    try {
      

      const response = await axios.get(purexsdk.url+'/base-assets',
              {}, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async getPairs(){
    try {
      

      const response = await axios.get(purexsdk.url+'/pairs',
              {}, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async listPairsProposal(proposed_pairs_arr){
    try {
      let data = {
               action_type: "LIST_PAIRS_PROPOSAL",
                 action_data : proposed_pairs_arr
              };
     
     // return {data:data};

      const response = await axios.post(purexsdk.url+'/validator_action',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async getPairsProposal(){
    try {
      

      const response = await axios.get(purexsdk.url+'/pairs-proposal',
              {}, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async voteForBaseAssetsProposal(hash, vote){ //hash -string, vote -true/false
    try {
      let data = {
               action_type: "VOTE_FOR_LIST_BASE_ASSETS_PROPOSAL",
               action_data : { vote: vote, hash: `${hash}` }
              };
     
     // return {data:data};

      const response = await axios.post(purexsdk.url+'/validator_action',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async voteForPairsProposal(hash, vote){ //hash -string, vote -true/false
    try {
      let data = {
               action_type: "VOTE_FOR_LIST_PAIRS_PROPOSAL",
               action_data : { vote: vote, hash: `${hash}` }
              };
     
     // return {data:data};

      const response = await axios.post(purexsdk.url+'/validator_action',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

//   curl --location 'http://127.0.0.1:'"$1"'/deposit2bridge' \
// --header "access-key: $ACC_KEY" \
// --header 'Content-Type: application/json' \
// --data '{
//             "asset": "'"$2"'",
//             "amount": "'"$3"'",
//             "network": "'"$4"'"
// }' 


  static async deposit2bridge(asset, amount, network){
    try {
      let data = {
              asset: `${asset}`,  
              amount: `${amount}`,
              network: `${network}`,
          };
     
    
      const response = await axios.post(purexsdk.url+'/deposit2bridge',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }  
  }


// curl --location 'http://127.0.0.1:'"$1"'/bridge2wdr' \
// --header "access-key: $ACC_KEY" \
// --header 'Content-Type: application/json' \
// --data '{
//   "asset": "'"$2"'",
//   "amount": "'"$3"'",
//   "network": "'"$4"'"
// }' 

  static async bridge2wdr(asset, amount, network){
    try {
      let data = {
              asset: `${asset}`,  
              amount: `${amount}`,
              network: `${network}`,
          };
     
    
      const response = await axios.post(purexsdk.url+'/bridge2wdr',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }  
  }



  // curl --location -s 'http://127.0.0.1:'"$1"'/users' \
  // --header 'Content-Type: application/json' \
  // --data '{
  //  "from":"0",
  //  "to" : "15"
  // }' | json_pp

  static async getUserData(from = "0",to ="1"){
    try {
      let data = {
              from: `${from}`,  
              to: `${to}`,
          };
     
    
      const response = await axios.post(purexsdk.url+'/users',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }   
  }


  static async getOwnUserData(){
    try {
      let data = {};
     
    
      const response = await axios.post(purexsdk.url+'/ownuserdata',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }   
  }

  static async getUserEthereumWalletBalance(asset){
    try {
      let data = {
          asset : asset
      };
     
    
      const response = await axios.post(purexsdk.url+'/own-balance-eth',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }   
  }



  static async deposit2bridge(asset, amount, network){
    try {
      let data = {
          asset : asset,
          amount: amount,
          network: network
      };
     
    
      const response = await axios.post(purexsdk.url+'/deposit2bridge',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }   
  }


  static async bridge2wdr(asset, amount, network){
    try {
      let data = {
          asset : asset,
          amount: amount,
          network: network
      };
     
    
      const response = await axios.post(purexsdk.url+'/bridge2wdr',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }   
  }


  static async postOrder(id,pair,price,stop_price,qty,timeInForce,type,side) {
    try {
      let data = {
               action_type: "PLACE_ORDER",
                 action_data : {
                  id: `${id}`,  
                  pair: `${pair}`,
                  price: `${price}`,
                  stop_price: `${stop_price}`,
                  qty: `${qty}`,
                  timeInForce:`${timeInForce}`,
                  type:`${type}`,
                  side: `${side}`,
                }
              };
     
     // return {data:data};

      const response = await axios.post(purexsdk.url+'/user_action',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async postOrders(ordersArr) {
    try {
      let data = {
               action_type: "PLACE_ORDER",
                 action_data : ordersArr
              };
     
     // return {data:data};

      const response = await axios.post(purexsdk.url+'/user_action',
              data, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  

  static async cancelOrder(id) { //id could aray of ids..
    try {
      const response = await axios.post(purexsdk.url+'/user_action',
              {
               action_type: "CANCEL_ORDER",
                 action_data : {
                  id: `${id}`
                }
              }, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }

  static async cancelOrders(idArr) { //id could aray of ids..
    try {
      const response = await axios.post(purexsdk.url+'/user_action',
              {
               action_type: "CANCEL_ORDER",
                 action_data : {
                  id: idArr
                }
              }, 
              {
                headers: {
                  'access-key': purexsdk.access_key,
                  'content-type': 'application/json'
                }
              }

      );
      return response.data;
    } catch (e) {
      return {error: e};
    }
  }



}

module.exports = purexsdk;



* * *

**ChatGPT:**

# purexsdk Documentation

This is the official documentation for the purexsdk. This SDK provides a set of methods to interact with the PureDex API.

## Installation

```bash
npm install --save purexsdk
```

## Initialization

Before using the SDK, you need to initialize it with the API URL and access key.

```javascript
const purexsdk = require('purexsdk');

purexsdk.init('https://myurl.io', 'your_access_key');
```

## Methods

### listBaseAssetsProposal(proposed_assets_arr)

This method is used to propose a list of base assets.

```javascript
let proposed_assets_arr = [
  {
    'symbol': 'ETH',
    'longName': 'Ethereum',
    'precision': 8,
    'blockchains': [
      {
        'name': 'Ethereum',
        'asset_addr': '0x0000000000000000000000000000000000000000'
      }
    ]
  },
  // More assets...
];

let response = await purexsdk.listBaseAssetsProposal(proposed_assets_arr);
```

### getBaseAssetsProposal()

This method is used to get the list of proposed base assets.

```javascript
let response = await purexsdk.getBaseAssetsProposal();
```

### getBaseAssets()

This method is used to get the list of base assets.

```javascript
let response = await purexsdk.getBaseAssets();
```

### getPairs()

This method is used to get the list of pairs.

```javascript
let response = await purexsdk.getPairs();
```

### listPairsProposal(proposed_pairs_arr)

This method is used to propose a list of pairs.

```javascript
let proposed_pairs_arr = [
  {
    'base': 'ETH',
    'quote': 'BTC'
  },
  // More pairs...
];

let response = await purexsdk.listPairsProposal(proposed_pairs_arr);
```

### getPairsProposal()

This method is used to get the list of proposed pairs.

```javascript
let response = await purexsdk.getPairsProposal();
```

### voteForBaseAssetsProposal(hash, vote)

This method is used to vote for a base assets proposal.

```javascript
let response = await purexsdk.voteForBaseAssetsProposal('proposal_hash', true);
```

### voteForPairsProposal(hash, vote)

This method is used to vote for a pairs proposal.

```javascript
let response = await purexsdk.voteForPairsProposal('proposal_hash', true);
```

### deposit2bridge(asset, amount, network)

This method is used to deposit to the bridge.

```javascript
let response = await purexsdk.deposit2bridge('ETH', '1.0', 'Ethereum');
```

### bridge2wdr(asset, amount, network)

This method is used to withdraw from the bridge.

```javascript
let response = await purexsdk.bridge2wdr('ETH', '1.0', 'Ethereum');
```

### getUserData(from, to)

This method is used to get user data.

```javascript
let response = await purexsdk.getUserData('0', '15');
```

### getOwnUserData()

This method is used to get the data of the current user.

```javascript
let response = await purexsdk.getOwnUserData();
```

### getUserEthereumWalletBalance(asset)

This method is used to get the balance of the user's Ethereum wallet.

```javascript
let response = await purexsdk.getUserEthereumWalletBalance('ETH');
```

### postOrder(id, pair, price, stop_price, qty, timeInForce, type, side)

This method is used to post an order.

```javascript
let response = await purexsdk.postOrder('order_id', 'ETH/BTC', '0.03', '0.02', '1.0', 'GTC', 'LIMIT', 'BUY');
```

### postOrders(ordersArr)

This method is used to post multiple orders.

```javascript
let ordersArr = [
  {
    'id': 'order_id',
    'pair': 'ETH/BTC',
    'price': '0.03',
    'stop_price': '0.02',
    'qty': '1.0',
    'timeInForce': 'GTC',
    'type': 'LIMIT',
    'side': 'BUY'
  },
  // More orders...
];

let response = await purexsdk.postOrders(ordersArr);
```

### cancelOrder(id)

This method is used to cancel an order.

```javascript
let response = await purexsdk.cancelOrder('order_id');
```

### cancelOrders(idArr)

This method is used to cancel multiple orders.

```javascript
let idArr = ['order_id1', 'order_id2'];

let response = await purexsdk.cancelOrders(idArr);
```

## Error Handling

All methods return a promise that resolves to the response data from the API. If an error occurs during the request, the promise will resolve to an object with an `error` property containing the error message.

```javascript
let response = await purexsdk.getBaseAssets();

if (response.error) {
  console.error('An error occurred:', response.error);
} else {
  console.log('Response data:', response);
}
```

## Note

All methods are asynchronous and should be used with `await` or `.then()`.



# purexsdk CURL Examples

This section provides examples of how to use the purexsdk API using CURL, which should be enough to build your own SDK for your
preffered programming language.

## Initialization

Before using the CURL commands, replace `your_access_key` and `https://myurl.io` with your actual access key and the API URL.

## Methods

### listBaseAssetsProposal

```bash
curl --location --request POST 'https://myurl.io/validator_action' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "action_type": "LIST_BASE_ASSETS_PROPOSAL",
  "action_data": [
    {
      "symbol": "ETH",
      "longName": "Ethereum",
      "precision": 8,
      "blockchains": [
        {
          "name": "Ethereum",
          "asset_addr": "0x0000000000000000000000000000000000000000"
        }
      ]
    },
    // More assets...
  ]
}'
```

### getBaseAssetsProposal

```bash
curl --location --request GET 'https://myurl.io/base-assets-proposal' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json'
```

### getBaseAssets

```bash
curl --location --request GET 'https://myurl.io/base-assets' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json'
```

### getPairs

```bash
curl --location --request GET 'https://myurl.io/pairs' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json'
```

### listPairsProposal

```bash
curl --location --request POST 'https://myurl.io/validator_action' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "action_type": "LIST_PAIRS_PROPOSAL",
  "action_data": [
    {
      "base": "ETH",
      "quote": "BTC"
    },
    // More pairs...
  ]
}'
```

### getPairsProposal

```bash
curl --location --request GET 'https://myurl.io/pairs-proposal' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json'
```

### voteForBaseAssetsProposal

```bash
curl --location --request POST 'https://myurl.io/validator_action' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "action_type": "VOTE_FOR_LIST_BASE_ASSETS_PROPOSAL",
  "action_data": {
    "vote": true,
    "hash": "proposal_hash"
  }
}'
```

### voteForPairsProposal

```bash
curl --location --request POST 'https://myurl.io/validator_action' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "action_type": "VOTE_FOR_LIST_PAIRS_PROPOSAL",
  "action_data": {
    "vote": true,
    "hash": "proposal_hash"
  }
}'
```

### deposit2bridge

```bash
curl --location --request POST 'https://myurl.io/deposit2bridge' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "asset": "ETH",
  "amount": "1.0",
  "network": "Ethereum"
}'
```

### bridge2wdr

```bash
curl --location --request POST 'https://myurl.io/bridge2wdr' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "asset": "ETH",
  "amount": "1.0",
  "network": "Ethereum"
}'
```

### getUserData

```bash
curl --location --request POST 'https://myurl.io/users' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "from": "0",
  "to": "15"
}'
```

### getOwnUserData

```bash
curl --location --request POST 'https://myurl.io/ownuserdata' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json'
```

### getUserEthereumWalletBalance

```bash
curl --location --request POST 'https://myurl.io/own-balance-eth' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "asset": "ETH"
}'
```

### postOrder

```bash
curl --location --request POST 'https://myurl.io/user_action' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "action_type": "PLACE_ORDER",
  "action_data": {
    "id": "order_id",
    "pair": "ETH/BTC",
    "price": "0.03",
    "stop_price": "0.02",
    "qty": "1.0",
    "timeInForce": "GTC",
    "type": "LIMIT",
    "side": "BUY"
  }
}'
```

### cancelOrder

```bash
curl --location --request POST 'https://myurl.io/user_action' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "action_type": "CANCEL_ORDER",
  "action_data": {
    "id": "order_id"
  }
}'
```

### cancelOrders

```bash
curl --location --request POST 'https://myurl.io/user_action' \
--header 'access-key: your_access_key' \
--header 'Content-Type: application/json' \
--data '{
  "action_type": "CANCEL_ORDER",
  "action_data": {
    "id": ["order_id1","order_id2"]
  }
}'
```