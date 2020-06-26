# How does it work?
If enabled by the server and the clan, at 1am a fee (set by the leader) is collected from the non-leaders.
A member that doesn't have enough money to pay it will be automatically kicked from the clan. The collected fee is added to the clan bank.

# Configuring
`member-fee-enabled: false`: this enables/disables the feature\
`max-member-fee: 200.0` this limits the fee, so leaders may not abuse the members\
`purchase-member-fee-set: false` enable this to charge the value below everytime a leader changes the fee value\
`member-fee-set-price: 1000.0` the value to charge for changes on the fee value
    

# Permission
`simpleclans.leader.fee`: allows the user to toggle the fee and set its value

`simpleclans.member.fee-check`: allows the member to check how much is the fee and if it's enabled

# Commands
`/clan toggle fee`: enables/disables the fee

`/clan fee set [amount]`: sets the fee value

`/clan fee check`: checks the status of the fee