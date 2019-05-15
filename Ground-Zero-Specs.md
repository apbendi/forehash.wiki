### Submit Prediction

* A user can type prediction into a textbox and select what kind/how much collateral to provide, with minimums enforced by the interface
* The user presses submit
* A hash of that prediction (and timestamp? and randnomness? and identifier code) is created
* The user is given exact text to copy and/or the option to download a file that contains the correct text
* The user is presses confirm
* A transaction publishes the hash to the blockchain and locks their collateral
  * ETH?
  * DAI?
  * Arbitrary ERC20?

### Reveal Prediction

* A user can see a list of all their predictions, indicating which have not been revealed
* A user can click "reveal", and is asked for a file or text blurb
* The interface determines if the text matches the hash and indicates as such
* If it does, the interface provides a submit proof button
* If the user selects "submit", their prediction text is submitted to the blockchain
* When the transaction is confirmed, the user will see a button to withdrawl their colleteral
* If pressed, a transaction is submitted which sends the collateral back to the user's address

