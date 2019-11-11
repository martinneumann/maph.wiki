# Backlog

This page contains the backlog of the product. It represents the requirements analysis. The entries in the backlog have diffrent types and are dynamically. Due to the constant further development and refinement of the product backlog, new product backlog items can be added and existing ones removed.

- Quality requirement
- Functional requirement
- User Stories
- Bugs 
- Enhancements  

[knowledge from this site](https://www.inloox.de/unternehmen/blog/artikel/scrum-grundlagen-einfach-erklaert-der-product-backlog/ )

## Product Backlog

This backlog contains the general requirement analysis. The backlog has an order. Stories which are up are well defined and become the status **Ready**. The stories or epics which are down are in status **Done** and needs a refinement. The priority of the story or epic should also be considered in the order. We define two stati for priority **High** and **Low**.

[knowledge from this site](https://www.agile-coaching.io/de/product-backlog/)

The structure captures the goals and vision of the product broken down to sub-features. For this high-level goals are defined. Each goal includes features, where the User Stories are included.

[knowledge from this site](https://www.perforce.com/blog/hns/need-inspiring-product-backlog-example-here-are-6)

### Vision

UNICEF is the United Nations Children's Fund (United Nations Children's Fund). Not only in the case of rapid emergency aid, but also in the case of long-term Reconstruction supports UNICEF, that children can grow up healthy and safe.[1]

One UNICEF project is the expansion and maintenance of the water system. The goal is that the people have directly where they live access to clean water. The wells built for this purpose
should function reliably in the long term. That is why UNICEF trains within of the Municipal Water Committees.[2]

The vision of the app is to support water committees founded by UNICEF in the management of the wells of a village digitally. The aim is to ensure that the wells are be subjected to regular maintenance in the village. Defective parts should be quickly replaced and damages to the well can be quickly repaired. In this way, it is ensured that the villagers are constantly supplied with fresh water. This supports, among other things, the prevention of diseases that are caused by contaminated water.

The app is mainly used by the members of the Water Committee. Connected to the app is the UNICEF, Spare Parts Warehouse and Well Construction Administration. Reports are sent to UNICEF by the water committees.  With the help of the spare parts warehouse, there is an overview of where and whether the required spare part is located. The connection to the well builders enables you to order a spare part. With the help of a photo of the defect spare part it can be identified.

The app is mainly used by the members of the Water Committee.
They use the app to

- have an overview of wells in the region
- exchange of information on experiences of other water committees
- replacement of defective parts with the help of instructions
- keep a record of any broken wells,
- order defective parts from the well builder,
- order defective parts from stock,
- manage water distribution to villagers,
- manage intake from water distribution.

UNICEF uses the connection to the app to

- get a status on the wells,
- keep donations transparent

The villagers are using the app to

- see which wells are active
- see where wells are located
- report a defective well
- get Instructions for repairing defective parts

[1]: https://www.unicef.de/informieren/ueber-uns/unicef-einfach-erklaert
[2]: https://www.unicef.de/informieren/projekte/afrika-2244/aethiopien-19270/wasserversorgung/9876

# Application Goals

1. Users can find wells using a map
2. Users can see the status and further information of a well
3. Users can see a well's maintenance history
4. Users can order/issue maintenance tasks
5. Users can receive information about how to repair a well
6. Users can report well malfunction
7. Users can receive data about the drinking water coverage
8. Well financial information is available in the application

#### Goal 1: The app has an overview of intact and defective wells of the region Ethiopia.

##### Feature 1.1: An interactive (zoom) map on which wells are displayed is included in the app.

<details open>
  <summary>User Story ID 1.1.1</summary>
  <p>As a general app user I want to know where the local wells are located.</p>
  <p>DoD:</p>
  <ul>
    <li>Wells are displayed in a map</li>
  </ul>
</details>

##### Feature 1.2: There is an indicator on which you can see whether the well is intact or defective.

<details>
  <summary>User Story ID 1.2.1</summary>
<p>As general app user I can see the status of wells.</p>
<p>DoD:</p>
  <ul>
    <li>Wells status is displayed in different colors as saved (green), unoperational (red), under maintenance (yellow)</li>
  </ul>
</details>

<details>
  <summary>User Story ID 1.2.2</summary>
<p>As a general app user I can select a well to see more detailed information.</p>
<p>DoD:</p>
  <ul>
    <li>Wells status is displayed in different colors as saved (green), unoperational (red), under maintenance (yellow)</li>
  </ul>
</details>

##### Feature 1.3: Wells can be marked as intact or defective.

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

##### Feature 1.4: New wells can be added.

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

##### Feature 1.5: Wells can be removed.

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

##### Feature 1.6: As soon as wells are marked as defective, a message is sent to the responsible person.

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

#### Goal 2: You can keep a log in the app about maintenance tasks that are performed on a wells were carried out.

##### Feature 2.1: A protocol form can be selected for a well.

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

##### Feature 2.2: The protocol form can be filled in and saved.
<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

##### Feature 2.3: There is an overview of existing protocols per well.
<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

#### Goal 3: Standard errors at the well can be corrected with the help of instructions.

##### Feature 3.3:

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

#### Goal 4: Defective parts can be ordered.

##### Feature 4.1:

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

#### Goal 5: The income from water distribution can be managed.

##### Feature 5.1:

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

#### Goal 6: The water distribution can be managed.

##### Feature 6.1:

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

#### Goal 7: Messages can be exchanged.

##### Feature 7.1:

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

#### Goal 8: There is an API for UNICEF with which the status of the wells can be viewed and a donation campaign can be triggered in the case of defective wells.

##### Feature 8.1:

<details>
  <summary>User Story ID 2.1</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

<details>
  <summary>User Story ID 2.2</summary>
  <p> As User I would like a list. </p>
  <ul>
    <li>List</li>
    <li>list</li>
  </ul>
  <p>sometext</p>
</details>

## Sprint Backlog

This backlog is more specific and contains tasks.



