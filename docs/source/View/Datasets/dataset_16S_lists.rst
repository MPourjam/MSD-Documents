.. Screenshots are commented out until the PNG files exist in docs/media/. To show one: delete the ".."
   line above its figure and remove the 3-space indentation of the figure block.

.. _Datasets 16S Lists:


Dataset Lists
~~~~~~~~~~~~~

A **dataset list** is a saved selection of 16S datasets under a name of your choice, for example all
datasets of one study or of one time point. You can load a list later instead of searching for the datasets
again, use it in queries, edit it, and combine it with other lists.

- A list only remembers *which* datasets it contains. Removing datasets from a list, merging, renaming or
  deleting lists **never changes or deletes the datasets themselves**.
- Your lists are private: only you can see, open and use them.
- A list can contain every 16S dataset you can see in the 16S table: datasets of your own projects and of
  projects in which you have the **View** right. You don't need the download or write right.

.. Screenshot placeholder: the 16S tab with the list dropdown (Load / Delete / Reset) and the
   "Manage my dataset lists" link above the table. Save as docs/media/Dataset_Lists_16S_Tab.png

..
   .. figure:: /media/Dataset_Lists_16S_Tab.png
       :align: center
       :scale: 50 %
       :alt: Dataset lists on the 16S tab


Creating a list
"""""""""""""""

#. On the **16S** tab, select the datasets in the table.
#. Click **Store Dataset List** below the table.
#. Check the selected datasets, enter a **Name** (at most 30 characters) and click **Submit**.

.. Screenshot placeholder: the "Datasets Selection" page with the selected datasets and the Name field.
   Save as docs/media/Dataset_List_Store.png

..
   .. figure:: /media/Dataset_List_Store.png
       :align: center
       :scale: 50 %
       :alt: Storing a new dataset list


Loading a list
""""""""""""""

Above the 16S table, choose a list in the dropdown and click:

- **Load**: the table shows only the datasets of this list.
- **Delete**: deletes the list (the datasets stay in MSD).
- **Reset**: the table shows all datasets again.


My dataset lists page
"""""""""""""""""""""

Click **Manage my dataset lists** above the 16S table to open the overview of all your lists:

- **Name**: click it to open the list.
- **Datasets**: the number of datasets in the list.
- **Status**: *In use by a waiting or running job* means that a job uses this list right now (see
  `Lists used by a job`_).

The page is also where you merge lists (see `Merging lists`_).

.. Screenshot placeholder: the "My 16S dataset lists" page with a few lists, one of them marked
   "In use by a waiting or running job". Save as docs/media/Dataset_Lists_Page.png

..
   .. figure:: /media/Dataset_Lists_Page.png
       :align: center
       :scale: 50 %
       :alt: My dataset lists page


Editing a list
""""""""""""""

Click the name of a list to open it. The page shows the datasets of the list in their order, with the
columns **Name**, **Accession**, **Project**, **Source**, **Target**, **Submitter**, **Raw** and
**Processed** (the last two with download icons, as in the 16S table).

.. Screenshot placeholder: an opened list with some datasets ticked, the "Rename list" field at the top
   and the "Remove selected from list" button below the table. Save as docs/media/Dataset_List_Detail.png

..
   .. figure:: /media/Dataset_List_Detail.png
       :align: center
       :scale: 50 %
       :alt: An opened dataset list

**Remove datasets from the list**

#. Tick the datasets you want to remove. The checkbox in the table header ticks all of them.
#. Click **Remove selected from list**.

The datasets are only taken out of this list; they stay in MSD and in your other lists. A list can't be
empty: to get rid of all its datasets, delete the list instead.

**Datasets that are no longer available**

If datasets of the list were deleted, or you lost the View right for their project, they are not shown in
the table. A note says how many datasets are no longer available. Click **Remove them from the list** to
clean the list up.

**Rename the list**

Enter the new name in **Rename list** (at most 30 characters) and click **Rename**.

**Delete the list**

Click **Delete this list** at the bottom of the page and confirm. Only the list is deleted, not the datasets.

A message at the top of the page confirms every change.


Merging lists
"""""""""""""

You can combine two or more lists into a **new** list:

#. Open **Manage my dataset lists**.
#. Tick two or more lists.
#. Enter the **Name of the new list** (at most 30 characters) and click **Merge into a new list**.

The new list contains every dataset of the ticked lists once, in the order of the lists. The ticked lists
stay as they are; delete them afterwards if you don't need them anymore. Datasets you can no longer see are
left out.

.. Screenshot placeholder: the "My 16S dataset lists" page with two lists ticked and a name entered under
   "Merge lists". Save as docs/media/Dataset_Lists_Merge.png

..
   .. figure:: /media/Dataset_Lists_Merge.png
       :align: center
       :scale: 50 %
       :alt: Merging two dataset lists


Lists in the Advanced Search
""""""""""""""""""""""""""""

In the advanced search of the 16S tab you can filter by your lists: choose the level **Dataset** and the
field **My dataset list**, then choose one or more of your lists as the search term. The extra choice
**(in none of my lists)** finds the datasets that are in none of your lists. Click **Filter** to apply the
search and **Refresh** to start over.

- Several lists in one line: datasets that are in *any* of these lists.
- More lines (with the **+** icon) are combined from top to bottom with the logic chosen in each line:
  **AND** (also matches the new line), **OR** (matches the lines before *or* the new line) and **NOT**
  (matches the lines before but *not* the new line).
- Lists can be combined with every other search field, for example a list and a sampling date.

Examples:

==========================================  =======================================================================
You want                                    Search lines
==========================================  =======================================================================
Datasets in list A or list B                1: *My dataset list* = A, B
Datasets in both list A and list B          1: *My dataset list* = A; 2: **AND** *My dataset list* = B
Datasets in list A but not in list B        1: *My dataset list* = A; 2: **NOT** *My dataset list* = B
Datasets that are in none of your lists     1: *My dataset list* = (in none of my lists)
List A plus datasets of another accession   1: *My dataset list* = A; 2: **OR** *Accession* = …
==========================================  =======================================================================

To keep the result, select the datasets in the table and click **Store Dataset List**. This is also how you
add datasets to a list: search for the list **OR** the new datasets, store the result as a new list and
delete the old list if you no longer need it.

.. Screenshot placeholder: the advanced search with two lines, "My dataset list" = A and NOT "My dataset
   list" = B, and the filtered table below. Save as docs/media/Advanced_Search_Dataset_List.png

..
   .. figure:: /media/Advanced_Search_Dataset_List.png
       :align: center
       :scale: 50 %
       :alt: Using dataset lists in the advanced search


Lists used by a job
"""""""""""""""""""

Similarity, parallel similarity and taxonomy queries read their list when they start. While such a job is
waiting or running, its list is marked *In use by a waiting or running job* and you can't remove datasets
from it. Renaming the list and using it for merging still work. As soon as the job has finished (see
:ref:`JobsView`), the list can be edited again.
