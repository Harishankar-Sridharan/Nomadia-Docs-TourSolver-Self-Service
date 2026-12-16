# Edit Vehicles from a Simulation

Test vehicle constraints without leaving your simulation or touching your permanent settings, then push the changes that work to the permanent settings of the vehicles.

## Before you begin

* Sign in to **TourSolver**.
* Optimize your deliveries and open the simulation. See [Optimize your Deliveries](operationsandroutemanagement-optimizeyourdeliveries.md).
* To check which vehicles the optimization used, click the truck icon (**View used and unused vehicles in the optimisation**) in the simulation toolbar. The **Vehicles usage** window lists each vehicle with its user, its status (**Used** or **Not used**) and its number of routes.

<figure><img src="../.gitbook/assets/TSEditVehicles_Usage_001.jpg" alt="The Vehicles usage window with the vehicle name, user name, status and number of routes of each vehicle"><figcaption></figcaption></figure>

## Feature overview

* **In-simulation vehicle editor**: The **Edit vehicles** button opens the full vehicle editor on top of your simulation results, so that you don't have to leave the simulation to edit the vehicle.
* **Editable optimization constraints**: The editor has the tabs **Time windows**, **Capacity**, **Skills**, **Breaks** and **Costs**. You can change the working hours, the capacity in kg and m³, the skills and the breaks of each vehicle.
* **Simulation-scoped changes**: The message **Changes stay in this simulation** reminds you that your edits apply only to this simulation. The permanent settings of the vehicle and your other simulations don't change.
* **Reoptimize**: Run the optimization again right away and see the effect of every change on the visits served, the total distance and the late visits.
* **Modified badge**: The vehicles that you changed in the simulation show a **Modified** badge, so that you tell them apart from the vehicles that use their permanent settings.
* **Push to permanent settings**: When a scenario works, copy the changes of the selected vehicles to their permanent settings, after you confirm.

<figure><img src="../.gitbook/assets/TSEditVehicles_001.jpg" alt="A simulation with the Edit vehicles, Reoptimize and Export buttons, the vehicle list and the map"><figcaption></figcaption></figure>

## Open the vehicle editor

1. In the simulation, click **Edit vehicles**.
2. In the editor, select the vehicle that you want to change, for example **Van 3 · R. Martin**.

<figure><img src="../.gitbook/assets/TSEditVehicles_002.jpg" alt="The Edit vehicles panel with the message Changes stay in this simulation, the vehicle Van 3 R. Martin and the Time windows, Capacity, Skills, Breaks and Costs tabs"><figcaption></figcaption></figure>

## Change the constraints of a vehicle

1. In **Working hours**, change the start or the end time, for example from **08:00** to **07:00**.
2. In **Capacity**, change the weight or the volume, for example from **1,200 kg** to **1,500 kg**.

<figure><img src="../.gitbook/assets/TSEditVehicles_003.jpg" alt="The Capacity tab with the working hours changed to 07:00 and the capacity being edited"><figcaption></figcaption></figure>

3. In **Skills**, click **+ Add skill** and select a skill, for example **Refrigerated**.
4. In **Breaks**, check or change the breaks, for example **Lunch 12:00 – 12:45**.
5. Click **Apply to simulation**.

<figure><img src="../.gitbook/assets/TSEditVehicles_004.jpg" alt="The Skills tab with the Tail lift and Refrigerated skills and the lunch break, with the changed values highlighted"><figcaption></figcaption></figure>

### Result

The changes apply only to this simulation. The vehicle is marked **Modified** in this simulation, while its permanent settings and your other simulations stay **Unchanged**.

<figure><img src="../.gitbook/assets/TSEditVehicles_005.jpg" alt="This simulation shows Van 3 as Modified with start 07:00, capacity 1,500 kg and the skills Tail lift and Refrigerated, while the permanent settings and the other simulations are Unchanged"><figcaption></figcaption></figure>

## Reoptimize the simulation

1. Click **Reoptimize**.

### Result

The indicators show the effect of your changes, for example more visits served, a shorter total distance and fewer late visits.

<figure><img src="../.gitbook/assets/TSEditVehicles_006.jpg" alt="The reoptimized simulation with 768 km, minus 44 km, and 2 late visits, minus 7, and the Modified badge on Van 3"><figcaption></figcaption></figure>

## Check which vehicles you changed

1. Look at the vehicle list of the simulation.

### Result

The vehicles that you changed in the simulation show a **Modified** badge. The other vehicles use their permanent settings.

<figure><img src="../.gitbook/assets/TSEditVehicles_007.jpg" alt="The vehicle list with a Modified badge on Van 3 and Van 5"><figcaption></figcaption></figure>

## Push the changes to the permanent settings

1. Select the check boxes of the **Modified** vehicles whose changes you want to keep.
2. Click **Push to permanent settings**.
3. In the **Push to permanent settings?** window, check the summary of the changes of each vehicle.
4. Click **Confirm and push**.

<figure><img src="../.gitbook/assets/TSEditVehicles_008.jpg" alt="The Push to permanent settings window with the changes of Van 3 and Van 5, and the Cancel and Confirm and push buttons"><figcaption></figcaption></figure>

### Result

The simulation changes become the permanent settings of the selected vehicles.

{% hint style="warning" %}
**Permanent change**: After you push, the new settings apply to the next simulations that use these vehicles. Check the summary before you click **Confirm and push**, or click **Cancel** to keep the permanent settings as they are.
{% endhint %}

## Tips

{% hint style="info" %}
**Plan freely**: Use the editor to test what-if scenarios, for example an earlier start or a larger capacity. Your permanent settings stay safe until you push.
{% endhint %}

{% hint style="info" %}
**Compare before you push**: Reoptimize after each change and compare the visits served, the total distance and the late visits before you push the changes.
{% endhint %}

{% hint style="info" %}
**Push only what works**: Select only the vehicles whose changes you validated. The other **Modified** vehicles keep their changes in this simulation only.
{% endhint %}

## Related topics

* [Modifying a Resource and Associated Constraints](../resource-and-vehicle-management/modifying-a-resource-and-associated-constraints.md)
* [Optimize your Deliveries](operationsandroutemanagement-optimizeyourdeliveries.md)
* [Edit Routes Manually: Reorder, Lock, and Undo](edit-routes-manually-reorder-lock-and-undo.md)
* [Winter Release 2027](../latest-updates/winter-release-2027.md)
