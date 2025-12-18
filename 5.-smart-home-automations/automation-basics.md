# Automation Basics

### **What Is an Automation?**

An automation is a rule made up of:

* **Trigger** – What starts the automation
* **Condition** (optional) – When it should run
* **Action** – What Lumi should do

{% hint style="info" %}
Automations run locally whenever possible for faster response times.
{% endhint %}

#### Automation Flow

```mermaid
flowchart LR
    A[Trigger] --> B{Condition}
    B -->|Met| C[Action]
    B -->|Not Met| D[No Action]
```

***

