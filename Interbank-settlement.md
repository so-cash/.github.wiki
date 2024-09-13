# 4. so|cash use cases

## 4.1. Interbank settlement 

In the basic scheme of `so|cash` the banks exchanges liabilities using vostro/nostro account that are commercial bank money. Hence, they hold with these balances a credit risk with the other bank.

In principle banks prefer to keep their liquidity in a central bank. For this it is necessary to enable a "redemption" scheme using central bank money.

### 4.1.1 Using the beneficiary's bank nostro

![image](https://github.com/user-attachments/assets/765257f3-9e13-4f1a-9cf9-7a013d997a71)
In the above diagram, once the commercial bank money transfer has been executed in the `so|cash` rail (commercial bank money), the debtor account has been debited and the beneficiary account has been credited, while the nostro account of the beneficiary's bank has been credited. All these happening in a single blockchain transaction.   
The beneficiary's bank now wants to settle his balance with the debtor's bank. To do this, it will initiate a wholesale Central Bank Digital Currency (wCBDC) payment request, providing a secret to the central bank system. With that secret, it will lock the balance in its nostro (using the hash of the secret) to confirm it dedicated that amount against a central bank payment hence instructing the Debtor's bank to make the wCBDC payment. Once the payment is completed in the wCBDC rail, the Debtor's bank receives the secret that it can use to debit the nostro account.

### 4.1.2 Using the debtor's bank nostro
When the Debtor's bank already has enough balance in its own nostro at the Beneficiary's bank, it can directly transfer that amount to the beneficiary's account, reducing at the same time the liability that the beneficiary's bank has on it (hence reducing its credit risk).

![image](https://github.com/user-attachments/assets/3de0a751-a422-41e5-b223-a26f92ee4597)

The step of a payment from the debtor account to the beneficiary can be fully atomic: The Debtor's bank sees that its account with the beneficiary's bank has enough liquidity, hence it debits the debtor's account, execute a transfer from its nostro account directly to the beneficiary's account. The beneficiary's bank executes this transfer as a local transfer.   
The debit of the debtor's bank nostro is advised to the debtor's bank so it can adjust its local balance.
