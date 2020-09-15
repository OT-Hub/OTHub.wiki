This release was focused on open sourcing all remaining aspects of the OT Hub source code as well as bug fixes.

### General
* Data grids across OT Hub replaced as part of open sourcing efforts
* Added dropdown to switch between Mainnet and Testnet in the navigation header
* Performing a manual online check for a node now adds that specific check into the history
* Exporting data from the website now gives you the raw data from the database without any processing done by the website. The format/columns will be different from the previous export functionality but the same data is available.
* Fixed some OT nodes not being detected as online due to an incorrect filter when searching for new nodes on the network
* Updated links across the website to use the new documentation/guide websites
* When performing online checks only nodes with blockchain activity in the last few months or were recently online are included. This will reduce potential spam issues arising from decommissioned nodes/ip addresses.

### Home Page
* Home page redesigned with new charts

### System Status Page
* System Status page redesigned and includes more information

### Data Holders List Page
* Renamed some of the column headers

### Data Holder Page
* Node uptime history now shows the last 3 days instead of 1 day
* Node uptime history can be zoomed in/out via mouse scroll

### Data Holder -> View Payouts in USD Page
* Added a summary section at the top
* Shows all payouts without any paging now

### Data Holder -> Payout Job Page
* Updated web3/metamask library
* Removed error message showing when you use a gas price higher than 20 gwei
* Split the screen into 3 sections

### Data Creators Page
* Added ```Last Job``` column

### Jobs Page
* Renamed ```Time``` column to ```Created```
* Added new column called ```Started``` which is the time the job was finalized

### Job Detail Page
* Timeline section has been redesigned (additional improvements to come in later versions)

### My Nodes Page
* Online indicator column has been added. This has a custom tooltip which lets you perform online checks without leaving the page.
* Adding nodes to be tracked in My Nodes has been reworked to be done through the new data grids

### Price Factor Calculator Page
* Larger range of parameter values are now possible to select
* Added USD equivalent reward to the calculation