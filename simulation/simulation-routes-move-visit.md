# Move a visit to another route

This page explains how to move a visit from one route to another with **Assign deliveries**. You choose the route of another deliverer or another day, and you place the visit in it.

## Before you begin

* Open a simulation. See [Simulation](simulation.md).
* Make sure that the deliverer and the day that you want already have a route in the **Routes** panel. You can assign a visit only to a route that exists.

## Steps

1. Go to **Simulation** > **Deliveries**.
2. Select the check box of the visit that you want to move.
3. Click the **Deliveries** drop-down arrow, and then click **Assign deliveries**.

![The Deliveries menu with Assign deliveries, with one visit selected](../.gitbook/assets/ts-move-visit-deliveries-menu.png)

4. On the **Assign a delivery to a route** page, select the deliverer of the route that must perform the visit, for example **Truck13**, and the day in the date field. The map shows the route that you choose.
5. Find your visit in the first row of the table. It is highlighted, its **State** is **To place**, and the badge at the top right shows **1 to place**.
6. Drag the highlighted row below the **Departure** row, to the position where you want the visit in the route. The table lists the stops of the route with their **Start**, **Actual visit duration**, **Drive duration** and **Quantity**.
7. Click **Assign** at the bottom of the page. To leave the page without a change, click **Cancel**.

![The Assign a delivery to a route page with the visit to place above the Departure row of Truck13](../.gitbook/assets/ts-move-visit-assign-page.png)

## Result

The visit is in the route that you chose. Check it in the **Assigned to**, **Planned day** and **Scheduled hour** columns of the **Deliveries** panel, and in the **Routes** panel.

## Tips

{% hint style="warning" %}
**Rows above the departure**: Visits that you leave above the **Departure** row are not assigned. They stay unplanned.
{% endhint %}

{% hint style="info" %}
**A deliverer without a route**: If the deliverer or the day has no route in the **Routes** panel, you cannot assign the visit to it. See [Edit routes manually: reorder, lock, and undo](../operationsandroutemanagement/edit-routes-manually-reorder-lock-and-undo.md).
{% endhint %}

## Related topics

* [Assign deliveries to a route](simulation-deliveries-assign.md)
* [Unassign deliveries](simulation-deliveries-unassign.md)
* [Manage routes](simulation-routes.md)
* [View a route](simulation-routes-view-route.md)
