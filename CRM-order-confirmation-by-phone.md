Case
====
Imagine that we want to create a way for a customer to confirm his order by phone right after the order is submitted to a CRM / Sales system.

After the order is placed the system must call the customer by phone and present him an IVR menu: "To confirm your order press 1, to cancel
you order press 0".

When the customer sends his choice using DTMF key the system must send this choice to the CRM / Sales system.

Solution
========
Let's review Salt master and minion configuration in order to implement the above case.

First we need Salt API webhook to be setup: