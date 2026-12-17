# Show Team and Vehicle Identifiers

Find the internal ID of each team and vehicle in the interface and in your exports, to connect TourSolver with the API and with your external planning or HR systems.

## Before you begin

* Sign in to **TourSolver**.
* Open the list of your teams and vehicles. On the **My deliverers** page, the **My teams** list shows each team with its departure address.

<figure><img src="../.gitbook/assets/TSResourceIDs_Real_001.jpg" alt="The My teams list of the My deliverers page with the name and the departure address of each team"><figcaption></figcaption></figure>

## Feature overview

* **ID column**: The list of teams and vehicles shows an **ID** column with the internal identifier of each item, for example **TM-0042** for a team and **VH-1187** for a vehicle.
* **IDs in exports**: The export file of the resources, for example **resources.csv**, starts with the **id** column, followed by the name and the type.
* **API ready**: The IDs in the interface and in the exports are the same as in the API, which makes integrations simpler.
* **Cross-referencing**: Use the IDs to match your teams and vehicles with the records of your external planning or HR systems.

<figure><img src="../.gitbook/assets/TSResourceIDs_001.jpg" alt="The list of teams and vehicles with the Type, Capacity and ID columns, with IDs such as TM-0042 and VH-1187"><figcaption></figcaption></figure>

## Find the ID of a team or a vehicle

1. Open the list of your teams and vehicles.
2. Look at the **ID** column.

### Result

Each team and each vehicle shows its internal ID next to its type and its capacity.

## Export the IDs

1. Export the list of resources.
2. Open the export file, for example **resources.csv**.

### Result

The file contains the **id**, **name** and **type** of each resource, separated by semicolons, for example **TM-0042;Team Alpha;Team**.

<figure><img src="../.gitbook/assets/TSResourceIDs_002.jpg" alt="The export resources.csv marked API ready, with the lines id;name;type, TM-0042;Team Alpha;Team and VH-1187;Van 12;Vehicle"><figcaption></figcaption></figure>

## Tips

{% hint style="info" %}
**Use the ID, not the name**: Names can change. Use the ID to match a team or a vehicle with your other systems.
{% endhint %}

{% hint style="info" %}
**Same IDs everywhere**: The ID that you see in the interface is the one in the exports and in the API, so you can check an integration directly in TourSolver.
{% endhint %}

## Related topics

* [Creating a Resource](creating-a-resource.md)
* [Where can I find my API key and the API documentation?](../faq/where-can-i-find-my-api-key-and-the-api-documentation.md)
* [Winter Release 2027](../latest-updates/winter-release-2027.md)
