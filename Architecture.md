# Architecture

This page outlines the general architecture and design principles of CHES and is mainly intended for a technical audience, and for people who want to have a better understanding of how the system works.

## Infrastructure

![CHES Architecture](images/ches_infra_architecture.png)  
**Figure 1 - The general infrastructure and network topology of CHES**

## Database Structure

![CHES Database ERD](images/ches_infra_erd.png)  
**Figure 2 - The current Entity Relational Diagram of the CHES DB**

## Message Queue State Machine

![CHES Queue States](images/ches_infra_queue_states.png)  
**Figure 3 - The internal queue states and valid transitions a message can have**
