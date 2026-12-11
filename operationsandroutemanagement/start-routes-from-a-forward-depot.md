# Start Routes from a Forward Depot

A **forward depot** is a depot close to the delivery area, where goods wait for the driver so that the route starts next to the first stop. For example, a driver who delivers in the city center no longer drives from the main depot to load: the goods are brought to a forward depot in the city, and the route starts there. You create the forward depot, choose which resources can use it, and set it as the departure location of the resources, so that the optimization plans the route from the forward depot. The resources can also reload at the depot during the route.

## Before you begin

* Sign in to **TourSolver** with a user profile that has access to the **Configuration** page and to **My deliverers**.
* Have the resources that deliver the area set up. For more information, see [Creating a Resource](../resource-and-vehicle-management/creating-a-resource.md).
* Know the address of the forward depot and its opening times.

## Feature overview

* **Forward depot**: A depot that you add in **Configuration** > **Vehicles & optimization** > **Manage depots**, with its address and its opening times.
* **Assign resources**: The resources that can use the depot. Leave it empty to let every resource use it, or select the resources of the area, for example **Truck1**.
* **Availability**: Set to **Yes** to make the depot available to the resources that are assigned to it.
* **Loading durations**: **Fixed loading/unloading duration**, **Fixed unloading duration** and **Loading/Unloading duration per unit** add the time spent at the depot to the planned route.
* **Departure location**: The address where the resource starts its route. Set it to the address of the forward depot.
* **First stop at depot** and **Last stop at depot**: Resource settings that make the resource load at the depot before its first visit, and go back to the depot after its last visit.
* **Reload/unload** and **Maximum number of reloads/unloads**: Resource settings that let the resource go back to a depot during the route to reload, and limit the number of reloads per day.

## Create the forward depot

1. Go to **Configuration**. Under **Vehicles & optimization**, click **Manage depots**.
2. Click **Actions**, and then click **Add**.

![The Actions menu of the Manage depots page](../.gitbook/assets/TSForwardDepot_001.jpg)

3. In the **General** tab, enter the **Name** of the depot, for example **Washington forward depot**.
4. In **Address**, select the country, type the address of the depot, and then select it in the list.
5. In **Assign resources**, select the resources that load at this depot.
6. Set **Availability** to **Yes**.

![The General tab of a new depot](../.gitbook/assets/TSForwardDepot_002.jpg)

7. Scroll down and enter the time needed to load the vehicle in **Fixed loading/unloading duration**, for example **00:20:00**. You can also enter a **Fixed unloading duration** and a **Loading/Unloading duration per unit**.

![The loading durations of the depot](../.gitbook/assets/TSForwardDepot_003.jpg)

8. Click the **Planning** tab, and enter the opening days and times of the depot. For more information, see [Set the opening times of a depot](plan-reloads-multi-depot-and-overnight-routes.md#set-the-opening-times-of-a-depot).
9. Click **Add**.

### Result

The forward depot is added to the **Manage depots** list, and its location is shown on the map.

## Start a resource at the forward depot

1. Go to **My deliverers**, and then click the **Open** icon of the team to see its resources.
2. Click the **Edit** icon of the resource.
3. In the **General** tab, click the **Edit** icon of **Departure location**.
4. Select the country, type the address of the forward depot, and then select it in the list.

![The Departure location of a resource](../.gitbook/assets/TSForwardDepot_004.jpg)

5. Click the **Loading Unloading** tab.
6. Set **First stop at depot** to **Yes**, so that the resource loads at the depot before its first visit.
7. Set **Last stop at depot** to **Yes** if the resource must go back to the depot after its last visit.
8. To let the resource reload at the depot during the route, set **Reload/unload** to **Yes**, and enter the **Maximum number of reloads/unloads** per day if needed.

![The Loading Unloading tab of a resource](../.gitbook/assets/TSForwardDepot_005.jpg)

9. Click **Save**.

### Result

The resource starts its route at the forward depot. The **Departure - Address** column of the team shows the address of the forward depot, and the next optimization plans the route from there, with the loading time at the depot before the first visit.

## Tips

{% hint style="info" %}
**Same address**: Use exactly the same address for the depot and for the **Departure location** of the resources, so that the route starts at the depot.
{% endhint %}

{% hint style="warning" %}
**Reloads and first and last stop**: If **First stop at depot** and **Last stop at depot** are both set to **Yes**, the resource never reloads during the route. To plan reloads during the route, see [Plan Reloads, Multi-Depot and Overnight Routes](plan-reloads-multi-depot-and-overnight-routes.md).
{% endhint %}

{% hint style="warning" %}
**Depot not used**: If the optimization doesn't use the forward depot, check that its **Availability** is **Yes**, that the resource is in **Assign resources**, and that the depot is open on the day of the route.
{% endhint %}

## Related topics

* [Create a Depot](../importanddatasetup/importanddatasetup-createadepot.md)
* [Plan Reloads, Multi-Depot and Overnight Routes](plan-reloads-multi-depot-and-overnight-routes.md)
* [Modifying a Resource and Associated Constraints](../resource-and-vehicle-management/modifying-a-resource-and-associated-constraints.md)
* [Configure Variable Speeds](../resource-and-vehicle-management/configure-variable-speeds.md)
