### 3.1. Interbank instruction between smart contracts

First let's consider the simple flow diagram below illustrating a transfer initiated by an account holder to a beneficiary in a different bank where the two banks have a correspondent relationship.


```mermaid
sequenceDiagram;
    actor Sender as Sender;
    participant SenderAccount as Sender's account;
    participant SenderBank as Sender's bank;
    participant BeneficiaryBank as Beneficiary's bank;
    participant BeneficiaryAccount as Beneficiary's account;
    Sender->>SenderAccount: Transfer instruction
    SenderAccount->>SenderAccount: Check sender allowed
    SenderAccount->>SenderBank: Transfer instruction
    SenderBank->>SenderBank: Check sender's balance sufficient
    SenderBank->>SenderBank: Check beneficiary's bank is a correspondent<br>(hence has a loro account)
    SenderBank->>SenderBank: debit sender's account <br>credit beneficiary's bank account
    SenderBank->>BeneficiaryBank: Transfer instruction
    BeneficiaryBank->>BeneficiaryBank: Check check caller is a correspondent
    BeneficiaryBank->>SenderBank: Check its account with sender's bank was credited
    BeneficiaryBank->>BeneficiaryAccount: Credit the beneficiary's account
    note over Sender,BeneficiaryAccount: Above is in a single transaction. Below is off chain.
    SenderBank-->>BeneficiaryBank: central bank transfer
    note over Sender,BeneficiaryAccount: When central bank transfer is confirmed
    SenderBank->>SenderBank: Debit beneficiary's bank account
```
In this diagram we see that for the beneficiary's bank to accept the transfer and credit its client (the beneficiary) it has to receive from the sender's bank a confirmation that it has put money on its account. For a bank, it is a commitment that it takes a liability toward the beneficiary's bank. 

Repayment of such liability can be done in many ways depending on the agreements between the banks. They can both agree to be paid on the net due to each other at the end of day by conventional means, or to be paid immediatly by a central bank transfer, or to be paid by a central bank transfer when the debt reaches a certain amount (etc). The action of repaying the debt can be initiated by a third party who would be entitled by the sender's bank to debit its account at the central bank and entitled by the receiving bank to clear the debt.

When paid, depending on how the payment is confirmed to be completed, someone must debit the liability of the sender's bank toward the beneficiary's bank. There are multiple approach to do this and so|cash does not impose a specific one but must provides the tools to interface with external solution.

So for smart contracts to be able to communicate between them, they must agree on a standard api to call on one side and to implement on the other side. The following is the current proposal for the interbank communication.

The endpoints that appears useful are (see `ISoCashInterBank` interface in the code):
* instructing a transfer between banks `interbankTransfer`, that provides the information of the beneficiary the amount to be transfered and any additional information that may be necessary. Remermber that the smart contracts of the banks manage one currency at a time.
* advising that the account of a bank has been credited or debited, so the other bank can update its nostro balance (necessary for the interbank transfer) `advice(amount, direction)`
* request a bilateral netting of the nostro balance `interbankNetting(amount)` so banks can agree to reduce each other' liabilities.