# Creating Shortcuts in Microsoft Fabric Lakehouse

Shortcuts in Microsoft Fabric allow satellite workspaces to reference tables from a centralized source Lakehouse (such as LH\_SOURCE\_DATA) without duplicating data. This guide walks through the step-by-step process of creating a table shortcut using the Fabric UI.

***

## Prerequisites

* You must have access to the target workspace and Lakehouse where the shortcut will be created.
* The source Lakehouse (e.g., LH\_SOURCE\_DATA) must have granted your security group read access.
* Your Lakehouse must already exist in your workspace.

***

## Step 1: Navigate to Your Workspace

Open Microsoft Fabric and go to your respective workspace. In this example, the workspace is **(Dev) DC Ops - Ch**. Click on the **Lakehouse** folder to view its contents.

You will see the workspace contents listed, including folders for Lakehouse, Notebook, Pipeline, Reports, and Semantic Model.

![Workspace view showing Lakehouse folder](.gitbook/assets/lakehouse_shortcuts_p1_img1.png)

***

## Step 2: Select Your Lakehouse

Within the Lakehouse folder, select the Lakehouse in which you want to create your shortcut. In this example, the Lakehouse is **LH\_DCOps** (of type Lakehouse) along with its associated SQL analytics endpoint.

![Lakehouse folder contents showing LH\_DCOps](.gitbook/assets/lakehouse_shortcuts_p2_img2.png)

***

## Step 3: Open the Table Shortcut Menu

In the **Explorer** panel on the left side, expand **Tables**. You will see the existing schemas (dbo, bronze, gold, silver) and the Files section.

Right-click on the schema where you want to create the shortcut (e.g., **bronze**), or click the ellipsis (**...**) next to Tables, and choose **New table shortcut**.

![Explorer panel showing context menu with New table shortcut option](.gitbook/assets/lakehouse_shortcuts_p3_img4.jpeg)

***

## Step 4: Choose the Shortcut Source

A **New shortcut** dialog appears showing available source types. Under **Internal sources**, select **Microsoft OneLake** (this is for referencing data within your Fabric environment).

External sources such as Amazon S3, Azure Blob Storage, Azure Data Lake Storage Gen2, Dataverse, and Google Cloud Storage are also available but are not used for internal Lakehouse-to-Lakehouse shortcuts.

![New shortcut dialog showing Microsoft OneLake under Internal sources](.gitbook/assets/lakehouse_shortcuts_p3_img5.png)

***

## Step 5: Select the Source Lakehouse

A data source selector appears showing all available Lakehouses and other data items across your organization. Select the source Lakehouse -- in most cases this will be **LH\_SOURCE\_DATA**.

The list shows each item's name, type, capacity region, owner, and location (workspace). Select the correct source and proceed.

![Data source selector showing LH\_SOURCE\_DATA selected](.gitbook/assets/lakehouse_shortcuts_p4_img6.png)

***

## Step 6: Pick the Table(s) to Shortcut

After selecting the source Lakehouse, you will see its table listing under the **OneLake** tree. Browse or search for the table(s) you need. In this example, the table **sn\_cmn\_location** is selected.

Check the box next to each table you want to create a shortcut for, then click **Next**.

![Table selection showing sn\_cmn\_location highlighted](.gitbook/assets/lakehouse_shortcuts_p5_img7.png)

***

## Step 7: Review and Rename (Optional)

A confirmation screen shows the shortcut details:

* **Shortcut location**: The target path in your Lakehouse (e.g., `LH_DCOps > Tables/bronze`)
* **Shortcut Name**: The name that will appear in your Lakehouse (defaults to the source table name)
* **Source**: The source path (e.g., `LH_SOURCE_DATA > Tables > bronze > sn_cm...`)
* **Status**: "Yet to create"

Use the **pencil (edit) icon** to rename the shortcut if needed. Note: if a shortcut with the same name already exists, Fabric will silently append `_1` to the name without warning.

![Shortcut review screen with edit and delete icons](.gitbook/assets/lakehouse_shortcuts_p6_img8.png)

***

## Step 8: Create the Shortcut

After reviewing the details, click the **Create** button at the bottom right of the dialog.

![Create button highlighted on the New shortcut dialog](.gitbook/assets/lakehouse_shortcuts_p6_img9.jpeg)

***

## Step 9: Verify the Shortcut

After creation, the shortcut appears in the Explorer panel under the target schema. In this example, **sn\_cmn\_location** now appears under `Tables > bronze` in **LH\_DCOps** with a shortcut icon indicating it references data from another Lakehouse.

The shortcut is now ready to use. You can query it via Spark notebooks or the SQL analytics endpoint just like a regular table.

![Explorer showing sn\_cmn\_location shortcut under bronze schema](.gitbook/assets/lakehouse_shortcuts_p7_img10.png)

***

## Key Points to Remember

* **No data duplication**: Shortcuts reference the source data in place. No physical copy is created.
* **Automatic updates**: When the source table is updated, the shortcut reflects the changes immediately.
* **Name collisions**: Fabric silently appends `_1` if a shortcut name already exists -- always verify after creation.
* **Permissions required**: You must have read access to the source Lakehouse (typically via a security group).
* **Cross-region note**: If your Lakehouse and the source are in different regions, a notice will appear indicating that data will be processed in the source region.
