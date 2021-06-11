# Introduction

With advancing digitalization, information-sharing platforms are becoming more vulnerable than ever before. The threat of losing your crucial data seems to be very likely. To overcome this problem - there are many encryption and decryption options available in the market that can secure your details as-and-when-required. However, there is still room for ambiguity or doubt on the data confidentiality while sharing it with your end-user. This insecurity also questions the authenticity of the data source, who is sharing data with you. Else, it could be an easy trap for phishing or other fancy trojans, which come along without invitation.

# The Big Question

Now, this begs a question to a common digital platform user, "if there is any concrete solution for protecting against this mistrust, by virtue of which you can share or open your data without worrying."

# The Potential Answer

Public Key Infrastructure (PKI) offers a layer-based encryption and decryption technique that can help to put a stop to those worries. It is a very intriguing way of sharing your critical data and as well as confirming if it is shared for a known source. Basically, it involves a set of two keys assigned to an individual: one is a ‘Public Key’, which is known to the public and has the information of a particular individual user (digital signature), and the other is ‘Private Key’, which is a personal key known to individual only. 

These keys can serve the purpose of encryption and as well as decryption, such as the ‘Private key’ belonging to a particular person encrypts the data to be shared, and only can be seen with the help of corresponding ‘Public Key’ belonging to that person, and vise-versa.
To understand – how this technique actually works, let’s assume the following example.

## Example
Zander wants to share very confidential data with his colleague, Mathew, who would take a crucial decision based on the information shared by Zander. They both have their own concerns regarding security. Being the sender, Zander wants to ensure that data shall only be viewed by Mathew; whereas being the recipient, Mathew wants to ensure if the information shared with him is originated from Zander only.
In such a case, PKI can help with ease to both parties in two steps:

1. At the sender end, Zander can secure the data by using the ‘Public key’ of Mathew at the first layer, which encrypts the crucial data, and further can add another layer of encryption by his Private Key. 
2. At the recipient end, Mathew only needs to use the Public Key of Zander to decrypt/read sender details; followed by his own Private Key to view the information. 

Thus, in this way, both can hold to each other’s expectations of security and authenticity respectively.

