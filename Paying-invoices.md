## 4.3. Paying tokenized invoices

One of the great benefits of shared ledgers is the versatility of the type of products that can be represented in it. And in particular the possibility to enable atomic operations between representations of different nature.

Here is an example where invoices are represented on chain (tokenized invoices) in a given standard (`so|invoice` for instance) and where banks also have deployed `so|cash` smart contracts.

The principles (tested in a prototype) are that the provider (company that sells goods or services) will create an invoice register (in the form of an NFT Factory - ERC-721).  
In this register (formally identified for the company), the provider will create a new invoice marking the amount, details of the invoices and identifying its client (as a reference only). In the invoice, when ready to be issued, the provider will create a side smart contract (invoice payment) where it will reference the invoice and indicate the `so|cash` account where it expects to be paid.  
The client will retrieve from the on-chain register the invoice that has its client reference and if approved will add to the invoice payment smart contract its own `so|cash` account from which it expects to pay.  
Then at time of payment, the client executes the invoice payment smart contract that will in a single operation 1) transfer the funds from the client's account to the provider's account and 2) set the status of the invoice to paid.

![image](https://github.com/user-attachments/assets/e934d5c6-c1f6-4329-9b1b-d1bc59bbbb20)

There are multiple benefits with this model, among which
- Instantaneous payment of the invoice against the change of the invoice status
- Ease of reconciliation between the list of invoices issued and paid (if they are paid, they are really paid)
- Fraud protection for the client that the invoice is genuine, not already paid, or with a valid beneficiary account
- Invoice transferability for supply chain finance: the provider can transfer the control of the invoice payment to the bank that accepted to advance the fund, hence enabling the bank to set its own account as beneficiary.