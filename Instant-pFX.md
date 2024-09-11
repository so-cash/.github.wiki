## 4.4. Instant payment with FX

In today's world performing a payment with an FX operation in the middle (pFX) is generally not immediate because the delivery of the foreign leg of the payment is often expected at spot (D+2) or at best the next day.

Services exists to perform quick FX transfer (TransferWise for instance) but they remain limited to retail use cases. 

With `so|cash` mixed with the Automated Market Making (AMM) mechanism it becomes possible to perform genuine instant, atomic pFX.

![image](https://github.com/user-attachments/assets/8a8eb1c1-9262-4a70-b937-9dbe7f016a5e)

Assuming an EUR/USD AMM smart contract (Liquidity pool) that holds its EUR liquidity in a EUR `so|cash` account at its bank and its USD liquidity in a USD `so|cash` account in a bank (the same or another). The Liquidity Pool is therefore in a legal entity to be a valid client of a bank and have a bank account (this is different from the DeFi AMM).

The payer presents itself to the AMM with its EUR `so|cash` account where he wants to be debited, with the amount to be transferred and with the USD `so|cash` account of the beneficiary. In addition, the payer allows the AMM to perform a transfer from its EUR account for the given amount (`approve()` function of the ERC20 standard).  

The AMM smart contract will, in a single transaction, 1) calculate the corresponding USD amount (less the fees) based on its AMM curve function, 2) transfer from the payer's EUR account to its own EUR account the indicated amount, and 3) transfer from its own USD account to the USD account of the beneficiary the amount calculated.

Each of the two transfers can be done between different banks, involving intermediaries, central banks etc.