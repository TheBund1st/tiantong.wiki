* Key Activities & Tasks
  * Make Digital Payment
    * Initiate Digital Payment Context
    * Accept Digital Payment Result
    * Pull Digital Payment Result
    * Expire Digital Payment Context
    * Retry Digital Payment Succeeded
  * Make Digital Refund
    * Initiate Digital Refund Context
    * Accept Digital Refund Result
    * Retry Digital Refund Succeeded
  * Reconcile Digital Payment
  * Reconcile Digital Refund
* Domain Models
  * Transactions
   * Digital Payment Context
   * Digital Refund Context
  * Entity Refs
   * Payable
   * Payee
   * Digital Payment Provider
 * Configurations
   * Payee to specify Digital Payment Provider Account
   * Digital Payment Method to delegate tasks to Digital Payment Provider
* Dependencies
  * Digital Payment Provider