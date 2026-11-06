
Once you have familiarized yourself with the [QC GUI overview](https://github.com/sorendorf14/QC-Application/wiki/QC-Application-GUI-Explanation-overview) and the other tutorials, it will be easier to understand how the app works and how to QC the data. This section will go over how to remove the data during the QC process. Throughout the tutorial, I may use the term "select" data instead of removal, because at some points you will want to select the data to re-add it. "Remove" and "select" may be used interchangeably throughout this tutorial, but they mean the same thing in this context. Deselect is usually used to indicate that we are "adding" that data back (e.g., not removing the data for QC). 

There are three ways to select data for removal (or to be un-removed). You can click the points on the time series, you can use box select, and you can use lasso select. You will also be able to use all of these to de-select the data and add it back in. 

First showing the point select option. The following gif shows how you can click on any data point to select it. This will either remove the data point or add the data point back in if you are deselecting a data point.  

Example of point selection:
<img width="1080" height="608" alt="point_sel" src="https://github.com/user-attachments/assets/8f05db08-7f9f-42b7-be0c-afa7850c8203" />

Example of point deselection:
<img width="1080" height="608" alt="desel" src="https://github.com/user-attachments/assets/c17d4271-d267-43f8-9bb2-d10bdc7ed73e" />

There are issues with the functionality of deselecting a data point which you might see in the deselection gif. This is detailed below and in the [issues](https://github.com/sorendorf14/QC-Application/issues/). 
**NOTE - ISSUES: There is a [lag in the color changing when deselecting the data](https://github.com/sorendorf14/QC-Application/issues/2). You will be able to see the correct color if you hover over the data point, but it will not revert back to the original color until you click on another data point.  Additionally, there is a random lag in [data points being properly selected](https://github.com/sorendorf14/QC-Application/issues/3). We are working on fixing these bugs and will update this in future releases.** 

If you want to remove (or de-select) multiple points at the same time, you can using both box select and lasso select. With box select, you will select data points by dragging a box:
<img width="1080" height="608" alt="boxsel" src="https://github.com/user-attachments/assets/5b9dbec1-aec1-41c1-a9cd-82f483c394e0" />

Lasso select is similar, except you can drag the shape that you wish to use:

<img width="1080" height="608" alt="lasso_sel" src="https://github.com/user-attachments/assets/be25b4ca-308d-4845-9fa2-dfc8575b22ef" />

You can use both of these to de-select previously removed data, as exemplified below with the lasso select tool:

<img width="1080" height="608" alt="lasso_desel" src="https://github.com/user-attachments/assets/347c97b7-be8f-4589-b3ea-e0d3d4a4f208" />

Look to the QC [gui](https://github.com/sorendorf14/QC-Application/wiki/QC-Application-GUI-Explanation-overview) explanation page to get more information on how to use the GUI and look at the [tall tower explanation]() to learn the differences between the standard and TT qc apps
 


<img width="1080" height="608" alt="undo" src="https://github.com/user-attachments/assets/3f1a029f-24b1-4e7e-a43e-bd04bd4cd1a0" />
<img width="1080" height="608" alt="boxsel" src="https://github.com/user-attachments/assets/56f32cbd-27be-4783-918e-1114b577eebe" />

<img width="1080" height="608" alt="lasso_sel" src="https://github.com/user-attachments/assets/be25b4ca-308d-4845-9fa2-dfc8575b22ef" />

Panel temperature, voltage, previous and next months cannot have data removed. you may get an error about it but it shouldn't break your code. if you wanted to qc this data, you would have to go and edit this code. 

<img width="960" height="281" alt="qcreload_temp_wspd_wdir" src="https://github.com/user-attachments/assets/cca6a719-0e21-477a-88f3-2c4b4879c07a" />
<img width="131" height="27" alt="lasso_icon" src="https://github.com/user-attachments/assets/ce5733d9-0a62-44dd-9a04-230cc2a4db68" />
<img width="441" height="86" alt="changelog" src="https://github.com/user-attachments/assets/b37f8e62-9f31-4e5c-87f0-34840703cf00" />
<img width="609" height="84" alt="boxsel_rmdata_wspd" src="https://github.com/user-attachments/assets/c599333a-49f1-4601-8a6a-6fee943ba670" />
<img width="133" height="32" alt="box_icon" src="https://github.com/user-attachments/assets/84e634c5-1007-4f1e-b22b-e77ab08f0a4b" />
<img width="1000" height="421" alt="b4_after_wspd_rmdata" src="https://github.com/user-attachments/assets/346789ca-f074-4af5-8c76-5e2cbff6811f" />
<img width="612" height="299" alt="changelog_rmdata_wspd_wdir" src="https://github.com/user-attachments/assets/4ee4fc74-1a3b-43a3-9f28-fec9a7b15459" />
<img width="953" height="291" alt="qcreload_prestemp" src="https://github.com/user-attachments/assets/79c83357-0f4f-4205-9430-3796b97cbf22" />


<img width="950" height="1000" alt="rmdata_b4_after_wspd_wdir" src="https://github.com/user-attachments/assets/57862231-61f1-4ba6-aab4-dffbef1b8936" />
<img width="612" height="197" alt="wspd_wdir_boxsel_rm" src="https://github.com/user-attachments/assets/8260be93-3079-46b7-b6c4-11b321b44404" />
<img width="609" height="195" alt="wspd_wdir_rmdata" src="https://github.com/user-attachments/assets/4500434d-ac72-4221-acd9-fb149f5a9b55" />
<img width="1000" height="389" alt="wspd_wdir_std_rm" src="https://github.com/user-attachments/assets/400252f4-52eb-4f8e-b617-777269a869cf" />

<img width="344" height="303" alt="zoom_wspd_wdir_boxsel" src="https://github.com/user-attachments/assets/0b640737-2da5-44a2-aee7-62580859c29d" />

