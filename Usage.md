```c#
public class HomeController : ControllerBase
{
     private readonly IErcasPay _ercaspay;

     public HomeController(IErcasPay ercaspay)
     {
          _ercaspay = ercaspay;
     }
}
```

Supported Methods inclue
```c#
// Fetch all the supported banks for USSD transfer
await _ercaspay.GetUSSDBankList();

// Initiate a card transaction
await _ercaspay.PayViaCard(transaction, card, deviceDetailsdeviceDetails, publicKeyFilePath);

// Initialize a bank transfer request
await _ercaspay.PayViaBankTranfer(transaction);

// Initiates a USSD transaction
await _ercaspay.PayViaUSSD(transaction, bankName);

// Receive OTP for card validation purposes
await _ercaspay.SubmitOTP(transactionRef, otp);

// Initiate the OTP resend
await _ercaspay.ResendOTP(transactionRef, gatewayReference);

// Retrieve detailed information about a specific transaction
await _ercaspay.FetchTransactionDetails(transactionRef);

// Retrieves the status of a transaction
await _ercaspay.FetchTransactionStatus(transactionRef, transactionStatus);

// Confirm the actual status of a transaction
await _ercaspay.VerifyTransaction(transactionRef);

// Verifies a card transaction and confirms its validity
await _ercaspay.VerifyCardTransaction(transactionRef);

// Cancel a transaction that has not yet been marked as completed
await _ercaspay.CancelTransaction(transactionRef);

// Retrieve the details of a card transaction based on the provided transaction reference
await _ercaspay.CardDetails(transactionRef);
```