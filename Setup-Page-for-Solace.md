# Solace PubSub+

[Solace PubSub+ Broker](https://solace.com)

This page assumes you have some familiarity with the Solace PubSub+ Broker. If not, you can read the [Solace Documentation)[https://docs.solace.com/All-Docs.htm].

## Connecting to Solace

The host, SMF port, username, password and VPN name are all required to connect with a Solace instance.

If you provide a value in the cfJndiName field, then the provider will use the JMS Connection Factory configured on the router and assigned to that name, otherwise it will create a local ConnectionFactory with default values.

## Looking up Topics and Queues

There are two ways for the Solace provider to fetch topics and queues:

1. Using JNDI. If you provide a comma-separated list of names in the queueJndiNames field, then the provider will 
retrieve those queues using JNDI.


2. Using the Management interface.

