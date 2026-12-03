# Supply Chain Management System: UML Modelling

**Report:** [report.pdf](report.pdf) (in Vietnamese) · Course: Unified Modelling Language, NEU · Group project (6 members)

## Goal
Model an SCM system that covers demand forecasting, supply planning, procurement, production, warehousing, order fulfilment and delivery, and integrates with **ERP, MES, WMS, OMS and TMS**.

## What I did
Produced and documented 9 UML diagrams:
- **Use Case:** 5 business roles plus 5 external systems.
- **Activity:** end-to-end order fulfilment with ATP checks, replenishment, production and POD confirmation.
- **State:** order lifecycle, including exception paths.
- **Class:** forecasting, product/inventory hierarchy, purchasing and sales classes.
- **Sequence:** order processing for the in-stock and out-of-stock cases.
- **Object, Package, Component** (provided/required interfaces).
- **Deployment:** load balancer, Nginx, Tomcat, MySQL primary/replica and Redis cache behind a firewall.
