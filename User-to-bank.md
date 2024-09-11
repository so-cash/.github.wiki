### 3.2 User to bank convention to a standard API

Users of a bank account managed on-chain will need to interact with the bank back office module to initiate transfers. This should be done through an intermediary smart contract dedicated to the representation of that account and integrating the specific controls that the bank and the client want to implement. This intermediary smart contract will be the interface between the account holder and the bank back office module.

In order to make the bank account as much as possible compatible with the industry standard the interface shall respect the `IERC20` interface convention. This will also enable the user to use any wallet that is ERC20 compatible to interact with its account.

The following gives an idea of the interface of the user bank account. If you want to see the full interface, please refer to the code.

```javascript
interface ISoCashOwnedAccount is IERC20Metadata {
  // Get the bank that manages the account
  function bank() external view returns (ISoCashBank);

  // functions to get identification of the account
  function name() external view returns(string memory);
  function iban() external view returns(string memory);
  function accountNumber() external view returns(AccountNumber);

  // an account can have a balance reserved for a certain purpose
  function lockedBalance() external view returns(uint256);
  // the unlocked balance can be used for transfer without condition
  function unlockedBalance() external view returns(uint256);
  // the full balance can be negative if the account is in overdraft
  function fullBalance() external view returns(int256);

  // make a transfer as an owner of the account or when allowed by the owner using ERC20 allowance
  function transferEx(RecipentInfo calldata recipient, uint256 amount, string calldata details) external returns (bool);

  // functions to lock, unlock and use locked funds
  function lockFunds(RecipentInfo calldata recipient, uint256 amount, 
              uint256 deadline, bytes32 hashlockPaid, bytes32 hashlockCancel, 
              string calldata opaque) external returns (bytes32 key);
  function unlockFunds(bytes32 key, string calldata secret) external returns (bool);
  function transferLockedFunds(bytes32 key, RecipentInfo calldata recipient, string calldata secret, string calldata details) external returns (bool);
}

```
