# Hewitt:
The **past week**, I have been **experimenting** with the _Leaflet_ maps and the COVID-19 data.

First, I **successfully ran the example code provided by the teachers** for this unit. I then wanted to **find a creative solution to automatically** get the **newest data directly from the internet** (without having to **download new data onto my computer daily** and run a **separate** _Python_ **script**). With [Mr. Hoel's](https://github.com/mdjhoel/Y9_19/blob/master/covid19/testapi.html) help, I tested a way **fetch data online** through an **[API](https://covid19api.com/)** using _[Axios](https://github.com/axios/axios)_. I also tried using a **different method**, by taking the data from **Johns Hopkins University** and **sending it through an online [converter](https://csvjson.com/csv2json)** to get a **JSON file**. I then used a **for loop algorithm** (similar to what I did in the **[first unit](https://github.com/459488/y9-web/blob/master/data.html)**) to create the **markers on the map** with the **appropriate data**, however I **couldn't get it to work properly** due to an **unknown error** with _Leaflet_.
![Image 1](https://github.com/Y9-Unit-3/Coronavirus-Dashboard/blob/master/wiki_photos/Screen%20Shot%202020-04-28%20at%2013.22.40.png)
![Image 2](https://github.com/Y9-Unit-3/Coronavirus-Dashboard/blob/master/wiki_photos/Screen%20Shot%202020-04-28%20at%2013.22.09.png)
I decided to just **follow the instructions from class** and use the **"manual"** method (**for now** at least) just to **ensure** we could have new data **working smoothly**. I did the following things:
1. **Wrangled** the data using _Google Sheets_:
   * **Uploaded** the newest data to my _Google Drive_;
   * **Opened the uploaded file** with _Google Sheets_;
   * **Deleted the columns** titled "FIPS", "Admin2", and "Combined_Key", which I **neither needed nor knew their purpose**;
   * **Eliminated** all **rows which do not have latitude and/or longitude coordinates**, because they would **disrupt the conversion** to _Leaftlet_ markers, which **require those coordinates to function properly**;
   * **Downloaded** the final data as "latest_wrangled_data.csv".
![Image 3](https://github.com/Y9-Unit-3/Coronavirus-Dashboard/blob/master/wiki_photos/Screen%20Shot%202020-04-28%20at%2021.31.05.png)
2. **Updated** the "convert.py" program to create markers to **fit the new data**:
   * **Changed the name** of the files _Python_ was going to **access** - instead of "3-22-20.csv", I **referenced my new .csv file** (called "latest_wrangled_data.csv") and changed the file where all the **markers are written on** from "leaf.txt" to "circles.txt"
   * **Switched the order of items** in "templist", as the **column order for the latest data** is **different** from the data convert.py was **originally tailored for**;
   * **Deleted** the "recoverradius" variable, as it would **make the circles too large**; with the **growing spread** of COVID-19, its **case statistics have increased** as well;
   * Used the **confirmed** cases instead of the **recovered** cases;
   * Made a **slight change** to the **popup when a circle is clicked**.
3. **Ran** convert.py in **command line**:
   * **Opened** _Terminal_ and **changed my current directory** (the cd command) to until I was in **appropriate** folder, checked by **printing working directory** (the pwd command);
   * **Verified** "convert.py" was there, by **listing the files** (the ls command) in that **directory and approving** that it was there;
   * **Typed** "python" (**indicating** that I was going to **prompt** a _Python_ program) and **entered the name of the function** I was using (convert.py) after a space.
![Image 4](https://github.com/Y9-Unit-3/Coronavirus-Dashboard/blob/master/wiki_photos/Screen%20Shot%202020-04-28%20at%2021.31.48.png)
4. **Copied the new text** in the "circles.txt" **document** into the index.html
5. **Created 2 functions** which I **called on** at the **beginning of the script**:
   * One to **set up the map itself** ("map()");
   * The other to put **all the markers** in ("markers()").
   * I put all the circles **into a function instead of just pasting** them into the _JavaScript_ so I could **collapse** the function, since the **circles** took up **over 3000 lines of code**, which **slowed down my machine**.
![Image 5](https://github.com/Y9-Unit-3/Coronavirus-Dashboard/blob/master/wiki_photos/Screen%20Shot%202020-04-28%20at%2021.31.23.png)
![Image 6](https://github.com/Y9-Unit-3/Coronavirus-Dashboard/blob/master/wiki_photos/Screen%20Shot%202020-04-28%20at%2021.30.54.png)