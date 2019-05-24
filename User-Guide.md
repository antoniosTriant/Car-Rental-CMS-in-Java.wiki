# User Guide / Components Specification

When the user launches the program, the Login View is showing up first. Logging out, also closes all other views and shows this view.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Login%20View.png)

*Figure 1: Login View*

If the program starts for the first time, or if there is no &quot;RentalServiceDatabase.dat&quot; file in the same directory of the JAR file, the user will see the following message before the login view:


![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/No%20Database%20file%20foun.png)

_Figure 2: No Database file found_


In that case, the user will have to login with password and username &quot;MASTER&quot;. This is the default account. Later the staff user can manage the database&#39;s users as he sees fit.

At a failed login, the following message prompts the user to try again:

![Failed Login](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Failed%20Login.png)

*Figure 3: Failed Login*

Successful login, shows the logged in user&#39;s profile, in this case, a staff member has logged in.

![Staff Member Profile](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Staff%20member%20Profile.png)

*Figure 4: Staff member Profile*

User&#39;s profile also shows the rented vehicles of that user:

![Customer Profile](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Customer%20Profile.png)

*Figure 5: Customer Profile*

Staff members can see all vehicles in the database while customers can only see the available vehicles. From the left, selecting Vehicles or Users (for Staff) will render the relevant table view.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/View%20of%20the%20Users%20Table%20(only%20for%20Staff).png)

*Figure 6: View of the Users Table (only for Staff)*

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/View%20of%20the%20Vehicles%20Table.png)

*Figure 7: View of the Vehicles Table (current is viewed by staff, but no rented out vehicles)*

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Rented%20out%20vehicles.png)

*Figure 8: Rented out vehicles*

Rented some vehicles on purpose of showing how the vehicle table is viewed by the customer since customers can only see available and not all the vehicles.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/View%20of%20the%20vehicles%20table%20viewed%20by%20customer.png)

*Figure 9:View of the Vehicles Table (current is viewed by customer, showing only the available vehicles)*

The legend under the Options menu on the left, helps to distinguish the different colorations in a table.

Staff members are able to insert new vehicles and users in the database or remove existing ones from it. Using the left menu to navigate to the relevant table, and then pressing the option that interests them.

Each insertion is validated for correct input first. Validation is done real time while the Staff member types for the credentials of the to-be-added member. Input validation is preferred over input prevention as it might be frustrating for the user, e.g. if the user is typing with their head down, it would be frustrating to prevent all the characters that were typed.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/User%20Insertion%20Validation.png)

*Figure 10: User Insertion Validation*

A date picker plugin is used to ensure that correct date format is inserted and to enhance user experience.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Vehicle%20Insertion%20Validation.png)

*Figure 11: Vehicle Insertion Validation*

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Vehicle%20added.png)

*Figure 12: Vehicle added*

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Insertion%20Changes%20immediately%20applied.png)

*Figure 13: Insertion Changes immediately applied*

Changes are immediately applied real time once the entry is inserted. User doesn&#39;t have to restart or refresh the program.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Added%20new%20customer.png)

*Figure 14: Added new customer*

Both tables, provide real time record searching via a searching text field and a dropdown menu that lists the categories of both the Vehicles and the Users.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Dropdown%20selected%20to%20show%20only%20Lorries.png)

*Figure 15: Dropdown selected to show only Lorries*

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Searching%20text%20contained%20in%20a%20vehicle%20entry.png)

*Figure 16: Searching text contained in a vehicle entry*

The two filtering components perform a combined search, e.g. if the Lorries are selected in the dropdown menu and the user types &quot;test&quot;, only the Lorry entries that contain the string &quot;test&quot; will show.

Double clicking on an entry, shows the selected profile of that entry whether it is a User or a Vehicle. Selected line is coloured blue.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Car%20Profile%20in%20a%20new%20window.png)

*Figure 17: Car Profile in a new window*

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Customer%20Profile%20in%20a%20new%20Window.png)

*Figure 18: Customer Profile in a new Window*

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Staff%20Profile%20in%20a%20new%20Window.png)

*Figure 19: Staff Profile in a new Window*

There is no limit as to how many windows a user can open. This increases the flexibility of the program as it comes to usability. If a change is made in one window, any affected windows that are open are updated real time.

In the following figure, the user has a car and a customer profile open.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Car%20and%20Customer%20profile%20open.png)

*Figure 20: Car and Customer profile open*

The Car that its profile is open, will be rented to the specified user. Changes are applied immediately as shown to the following figure.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Rented%20out%20Vehicle.png)

*Figure 21: Rented out Vehicle*

Returning the vehicle, is as simple as pressing the Return button shown in the figure above.

The functionality to upload images for either User and Vehicle profiles is implemented by integrating the DropBox API.

Methods to download the images are declared but are not included and commented out of the implementation for the reason that downloading an image from DropBox stalled the execution of the program and froze the GUI. This can be solved by making a dialog appear to inform the user that image download is in progress. The image then should be stored temporarily on the client machine, to avoid repeated downloads of the same image.

Pressing a button to any of the profiles, either Vehicle or User, will bring the file selection menu as seen below:

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Selecting%20profile%20image.png)

*Figure 22: Selecting profile image*

Pressing Open, freezes the GUI and informs the user that image uploading is in progress.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Image%20upload%20in%20progress.png)

*Figure 23: Image upload in progress*

Once the upload is completed, a message informs the user of the success.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Successful%20image%20upload%20to%20DropBox.png)

*Figure 24: Successful image upload to DropBox*

There is of course image validation, and the user cannot upload any file. Only JPG and PNG formats are allowed. The file selection menu prevents the selection of any other file format.

In case a problem occurs while the user tries to upload an image, for example a connection problem, the program handles that by informing the user of the failure.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Image%20uploading%20failure.png)

*Figure 25: Image uploading failure*

Once an image is successfully uploaded, it is visible in the DropBox relevant directory.

![](https://github.com/antoniosTriant/Car-Rental-CMS-in-Java/blob/master/documentation/images/Image%20in%20dropbox.png)
*Figure 26: Image in DropBox*