## Event Name | Caller

Description...

Contains... - Data can be sent along with the event, accessed via ```event.detail```

### Related Event | Caller

Description..


***


# Events

##### Table of Contents
- [CSDT-check-support](#CSDT-check-support)
  - [CSDT-response-check-support](#CSDT-response-check-support)
- [CSDT-portal-open](#CSDT-portal-open)
  - [CSDT-response-portal-open](#CSDT-response-portal-open)
- [CSDT-y-update](#CSDT-y-update)

***

<a name="CSDT-check-support"/>

## CSDT-check-support | Parent

Used to check whether the child site supports CSDT.

<a name="CSDT-response-check-support"/>

### CSDT-response-check-support | Child

Sent to the parent if a child site receives a [CSDT-check-support](#CSDT-check-support) event.

Contains the CSDT version number.


***

<a name="CSDT-portal-open"/>

## CSDT-portal-open | Parent

Notifies the child site that a portal has been opened up into it - by portal we mean that the user can now enter into the child site from the parent site. What this specifically means depends on the implementation.

Contains data types it is asking the child site to send back.

<a name="CSDT-response-portal-open"/>

### CSDT-response-portal-open | Child

Contains data the parent site requested.


***

<a name="CSDT-y-update"/>

## CSDT-y-update | Any

Automatically fired when the ydoc is updated. Incoming CSDT-y-update events automatically update the local ydoc.

Contains the updated ydoc data.

