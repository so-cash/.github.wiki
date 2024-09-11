## 3. The `so|cash` framework 

The `so|cash` framework uses the blockchain as an IT infrastructure to replicate the correspondent banking model.

Each bank participating will host a back office module per currency in the form of a smart contract. Such module manages the volume of cash that are the liabilities to its customers.   
Each account holder will be granted an account represented on-chain and created by the bank in the form of a dedicated smart contract linked to the back office module. This account will represent the interface for the account holder to see its balance, initiate transfers or delegate its rights to make transfer.

When a transfer is initiated by a customer, on its smart contract account, to a beneficiary, the instruction is transfered to the back office module where the different transfer rules are implemented. If the beneficiary account is managed in the same back office module, then it can be implemented as local transfer (like a stable coin transfer logic). However if the transfer involves a beneficiary that is in another bank, the on-chain back office module should be in capacity to reach the smart contract of the beneficiary's bank via a smart contract call.

Therefore some convention need to be agreed between the banks to enable the back office modules to communicate in a similar way as the existing swift messages today reflect the conventions used. 

A high level representation of an account smart contract and a bank back office module is:

```https://asciiflow.com
            ┌┬─────────────────────┬┐                
            ││ ISoCashOwnedAccount ││                
            │├─────────────────────┤│                
  Client───►││     IHTLCPayment    ││     Off-chain  
            │├─────────────────────┤│    third party 
            ││    IERC20Metadata   ││      program   
            └┴─────────┬───────────┴┘        │       
                       │                     │       
                       │                     │       
                       │                     │       
                 ┌┬────▼─────────────────────▼────┬┐ 
                 ││       ISoCashBankExternal     ││ 
                 │├──────────┬────────────────────┤│ 
                 ││          │                    ││ 
┌─────────────┐  ││          │                    ││ 
│             │  ││          │      state &       ││ 
│ Other bank  ├──┼► ISoCash- │                    ││ 
│    smart    │  ││ InterBank│                    ││ 
│   contract  │  ││          │    implementation  ││ 
└─────────────┘  ││          │                    ││ 
                 ││          │                    ││ 
                 │├──────────┴────────────────────┤│ 
                 ││     ISoCashBankBackOffice     ││ 
                 └┴───────────────▲───────────────┴┘ 
                                  │                  
                                  │                  
                                Off-chain            
                              Bank program           
                                                           
```

This section details some elements of this diagram, but to get more details go to the [contracts documentation](https://github.com/so-cash/contracts).

