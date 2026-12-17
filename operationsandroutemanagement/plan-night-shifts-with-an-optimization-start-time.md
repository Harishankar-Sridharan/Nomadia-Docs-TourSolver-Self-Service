# Plan Night Shifts with an Optimization Start Time

Start your optimization at a time of day, for example 6:00 PM, so that night crews that start before midnight and finish after it are planned correctly, and day crews that have already gone home move to the next day automatically.

## Before you begin

* Sign in to **TourSolver**.
* Set the working hours of your resources, including the night shifts, for example **10:00 PM – 6:00 AM**. See [Modifying a Resource and Associated Constraints](../resource-and-vehicle-management/modifying-a-resource-and-associated-constraints.md).
* Open the optimization window. In a simulation, select the deliveries and click **Optimize**. The window shows the period in **From** and **To**, and the **Start time** and **End time** of each deliverer. See [Optimize deliveries](../simulation/simulation-deliveries-optimize.md).

<figure><img src="../.gitbook/assets/TSNightShift_Optimize_001.jpg" alt="The Optimization window with the From and To days and the Start time and End time of each deliverer"><figcaption></figcaption></figure>

## Feature overview

* **At time**: A new field next to the start date of the optimization scope (**Starting on**). It sets the time of day when the plan starts, for example **6:00 PM** for tonight's planning.
* **Default 12:00 AM**: The default value is **12:00 AM**. With this value, your existing plans run exactly as they do today.
* **Start day column**: The resource list shows **D** (the first day of the plan) or **D+1** (the next day) for each resource, so that you see where each crew is planned before you optimize.
* **Automatic move to D+1**: The resources whose working hours on day 1 end at or before the start time move to **D+1** automatically. You no longer move each day crew to the next day by hand.
* **Trimmed shifts**: A shift that runs across the start time stays on day 1 and is trimmed to start at the start time. It shows a **trimmed** tag.
* **Overnight shifts**: A shift that ends earlier than it starts, for example **10:00 PM – 6:00 AM**, ends on the next day. The end time shows **(D+1)**.
* **Start day explanation**: Hover over a **D** or **D+1** badge to see the planned window of the resource and the reason for its start day.

<figure><img src="../.gitbook/assets/TSNightShift_001.jpg" alt="The resources of tonight's plan with day crews, an evening crew and night crews, and the label Optimization from 6:00 PM"><figcaption></figcaption></figure>

## Set the start time of the optimization

1. Open the optimization scope.
2. In **Starting on**, check the first day of the plan, for example **Mon 12 Jan**.
3. Next to **Starting on**, check the **At time** field. Its default value is **12:00 AM**.

<figure><img src="../.gitbook/assets/TSNightShift_002.jpg" alt="The Optimization scope window with Starting on Mon 12 Jan and the new At time field set to its default value, 12:00 AM"><figcaption></figcaption></figure>

4. In **At time**, enter the time when the planning starts, for example **6:00 PM**.

### Result

The **Start day** column updates instantly:

* **Day van 04** (8:00 AM – 5:00 PM) and **Depot shuttle** (10:00 AM – 6:00 PM) end at or before 6:00 PM, so they move to **D+1**.
* **Evening crew 2** (2:00 PM – 10:00 PM) runs across 6:00 PM, so it stays on **D**, trimmed to **6:00 PM – 10:00 PM**.
* **Night crew A** (10:00 PM – 6:00 AM) and **Night crew B** (8:00 PM – 4:00 AM) start after 6:00 PM, so they stay on **D**, and their end time shows **(D+1)**.

<figure><img src="../.gitbook/assets/TSNightShift_003.jpg" alt="The Optimization scope with At time 6:00 PM and the Resources list with the Start day column: D+1 for the day crews, D with a trimmed tag for the evening crew, and D with a (D+1) end for the night crews"><figcaption></figcaption></figure>

## Check the start day of each resource

1. Look at the **Start day** column of the resource list.
2. Check the trimmed shifts, for example **Evening crew 2**, which starts at the start time.

<figure><img src="../.gitbook/assets/TSNightShift_004.jpg" alt="The Evening crew 2 row highlighted, trimmed to 6:00 PM – 10:00 PM and kept on day D"><figcaption></figcaption></figure>

3. Check the overnight shifts. The end of a shift such as **10:00 PM – 6:00 AM** is read as the next day.

<figure><img src="../.gitbook/assets/TSNightShift_005.jpg" alt="The timeline of Night crew A, which starts at 10:00 PM on day D and ends at 6:00 AM on day D+1"><figcaption></figcaption></figure>

### Result

Every resource shows **D** or **D+1** in the **Start day** column.

<figure><img src="../.gitbook/assets/TSNightShift_006.jpg" alt="The Start day column highlighted, with D+1 or D for every resource"><figcaption></figcaption></figure>

## See why a resource starts on D or D+1

1. In the resource list, hover over the **D** or **D+1** badge of a resource.

### Result

A tooltip shows the **Planned window** of the resource and the reason for its start day. For example:

* **Day van 04**: planned on **Tue 13 Jan · 8:00 AM – 5:00 PM**, because its day-1 hours end at 5:00 PM, at or before the 6:00 PM threshold.

<figure><img src="../.gitbook/assets/TSNightShift_007.jpg" alt="The tooltip of the D+1 badge of Day van 04 with the planned window Tue 13 Jan 8:00 AM – 5:00 PM and the reason"><figcaption></figcaption></figure>

* **Night crew A**: planned on **Mon 12 Jan · 10:00 PM – 6:00 AM (D+1)**, because it starts after the 6:00 PM threshold, so it stays on day 1.

<figure><img src="../.gitbook/assets/TSNightShift_008.jpg" alt="The tooltip of the D badge of Night crew A with the planned window Mon 12 Jan 10:00 PM – 6:00 AM (D+1) and the reason"><figcaption></figcaption></figure>

## Go back to the default start time

1. In **At time**, enter **12:00 AM**.

### Result

Every resource is on day 1 again, and the plan runs as it does without a start time.

## Tips

{% hint style="info" %}
**Nothing changes by default**: Leave **At time** at **12:00 AM** for your day plans. You set a start time only for the plans that start in the evening.
{% endhint %}

{% hint style="info" %}
**Check before you optimize**: Change the start time and look at the **Start day** column. It updates instantly, so you see where each crew is planned before you click **Optimize**.
{% endhint %}

{% hint style="info" %}
**Let each assignment explain itself**: Hover over the start day badges instead of checking the working hours of each crew by hand.
{% endhint %}

## Related topics

* [Optimize your Deliveries](operationsandroutemanagement-optimizeyourdeliveries.md)
* [Optimize deliveries](../simulation/simulation-deliveries-optimize.md)
* [Modifying a Resource and Associated Constraints](../resource-and-vehicle-management/modifying-a-resource-and-associated-constraints.md)
* [Winter Release 2027](../latest-updates/winter-release-2027.md)
