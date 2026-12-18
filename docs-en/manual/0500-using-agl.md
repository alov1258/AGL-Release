# 5 Using AGL

This chapter describes how AGL is used from day to day: checking your DCs and course, working in the graphics, and importing routes.

## 5.1 DC Checker Tab

Once initialisation is complete, the DC Checker Tab buttons become enabled. Additionally, any current DCs will be downloaded into the Delay Commands window. The tab should look like this once fully configured.

<img src="../img/screens/main.dc-checker.png" alt="" width="900">

The features of this tab are described below.

**Buttons that wait for data.** A button that needs the weather or the boat data is greyed until they are loaded. **Open DC table** <img src="../img/icons/dc-data-table.png" alt="" class="inline-icon" height="18"> waits for the weather only (not for the DCs). **DC Edit** <img src="../img/icons/dc-edit-table.png" alt="" class="inline-icon" height="18"> and the two waypoint filter buttons (<img src="../img/icons/filter.png" alt="" class="inline-icon" height="18"> and <img src="../img/icons/document-save-5.png" alt="" class="inline-icon" height="18">) wait for the weather and the boat, as the check buttons do. The graphics toolbar follows the same rule for its command buttons (the checks, BBQ, Set waypoints, routes, DC Edit, Set start, the waypoint and polar file buttons and the filters), and they are greyed again while a new polar loads. The view, zoom, AIS, grib and information buttons come on at the same moment the first time and then stay on. The **Leaderboard** tab cannot be chosen until the first complete boat list has arrived, and the **Chats** tab not until the chat room list has arrived from the server.

### 5.1.1 Context Sensitive Editing Menus

There are two menus that can be used for copy and paste. The first is **Edit** which shows this menu.

<img src="../img/manual/image90.png" alt="" width="273">

The second can be accessed by right mouse click in the Delay Commands window.

<img src="../img/manual/image91.png" alt="" width="273">

### 5.1.2 Set Button<img src="../img/icons/go-next.png" alt="" class="inline-icon" height="24">

This button is used to set any DCs that have been pasted into the window. The set operation will

1.  Check that all DCs are valid.

2.  Remove any duplicate DCs. That is, if the next DC command and value is the same as the previous, it will be deleted.

3.  Check that the bearing between two subsequent **cc** type DCs is less than 170 degrees. If not, the following dialog will appear

<img src="../img/manual/image92.png" alt="" width="163">

**Yes** will ignore and set the DCs, **No** will abort the setting process and allow editing.

The offending DC dates will be written back to the Feedback area as shown below.

<img src="../img/manual/image93.png" alt="" width="231">

4.  Delete any DCs that are stale (that is, older than now).

5.  Delete any DCs on the server that do not match those in the DC area. Note that only one DC at a time can be deleted, so this may take a while depending on internet speed.

6.  If the race has not started, check that there is a DC before the race start time. If not, the user is asked if the first DC can be changed to 10 minutes before the race start.

7.  Update with the current valid set.

If the DCs include performance loss (PL) blocks, a DC that latency has made late (outside the **Recovery Time** setting) is sent again until its time is right, and the DCs on the server are checked against the DC area after the Set (up to 3 tries).

**Note**: A DC record must be in this format:

2016/05/27 01:51:00 twa 138.45

### 5.1.3 Refresh Button<img src="../img/icons/arrow-refresh.png" alt="" class="inline-icon" height="24">

The refresh button will request the list of current DCs from the server and display them.

### 5.1.4 Delete Button <img src="../img/icons/dialog-cancel-3.png" alt="" class="inline-icon" height="24">

To delete all DCs, click the delete button . To delete a subset, highlight those to be deleted.

<img src="../img/screens/dlg.set-dc-delete-the-dcs.png" alt="" width="379"><img src="../img/manual/image95.png" alt="" width="304">

A confirmation popup will be displayed. Yes will delete and No will cancel.

### 5.1.5 Snapshot Button<img src="../img/icons/camera-photo_go.png" alt="" class="inline-icon" height="24">

This is used for debugging purposes and is needed to report any strange behaviour. It writes the Feedback text, and the same files as **Help > Mail logs...** (the race's logs, the hub logs and the state and about files, with keys, tokens and passwords removed), into one zip file in the race folder. No mail is opened and no folder window shows. Feedback says when the zip has been written. The Logger tab has a snapshot button of its own, which writes a text file.

The zip is named *feedback\_&lt;Race_ID&gt;\_&lt;date&gt;.zip*, for example *feedback_935_2026_12_11_14_52.zip*.

### 5.1.6 Display Graphics Button<img src="../img/icons/applications-internet.png" alt="" class="inline-icon" height="24">

Will display the OpenGL Graphics window.

**Note:** Scaling has been applied to the course waypoints in the classic graphical checker. The cross size is 10 metres across. The OpenGL crosshairs box is 10 m across as shown in the next figure.

<img src="../img/manual/image96.png" alt="" width="900">

The <img src="../img/icons/reset_graphics.png" alt="" class="inline-icon" height="18"> button restarts the graphics window (it can lock up and hang; this fixes the issue)

### 5.1.7 Alternate Polar Chooser <img src="../img/icons/polar.png" alt="" class="inline-icon" height="24">

This will open the alternate polar file chooser and set up AGL to use the selected polar.

### 5.1.8 Show Polar Diagram <img src="../img/icons/show_boat_polar.png" alt="" class="inline-icon" height="24">

<img src="../img/manual/image98.png" alt="" width="281">This will open the boat polar diagram. The black polar curve shows the current speed curve being used. The black line is the current TWA; it is a separate line and is not part of the polar curve. The diagram is always on top, hit the close button to hide the diagram.

<img src="../img/manual/image99.png" alt="" width="135">The drop-down menu has three options, Default, Low Wind (&lt; 6 kts), and User. If user is used, the user will be required to enter the upper TWS to use for the curves.

The diagram also shows the Max VMG lines for both beating and running. The max SPD line shows the TWA that will achieve the maximum boat speed at that wind strength. Hovering the mouse over the diagram will show the TWS, Boat Speed (BS), TWA and VMG at that point.

### 5.1.9 DC Data Table <img src="../img/icons/dc-data-table.png" alt="" class="inline-icon" height="24">

This will launch the DC Data Table. Operation is described in section [6 DC Data Table](0600-dc-data-table.md#6-dc-data-table).

<img src="../img/manual/image100.png" alt="" width="900">

### 5.1.10 Check DCs Button <img src="../img/icons/emblem-important-3.png" alt="" class="inline-icon" height="24">

This button will take whatever DCs are shown in the DC window and convert them into a plot as shown below.

**OpenGL Version of The DC Checker**

<img src="../img/manual/image101.png" alt="" width="900">

**Note:** If the first DC time falls inside the haulback period (one hour before the race start), the trace is modified to reflect the result in the real race. No changes are made to the actual DCs. This works in the following way.

A scan of the DCs is made and the last DC before the race start is determined. Any DCs earlier than that one are ignored ( the last DC to fire in the haulback period sets the boat’s course, the others are redundant). The time of that DC is adjusted to the race start time and the remaining DCs are then computed. This prevents the drift in the trace caused by the boat having velocity, but not actually moving in the haulback period.

We can now talk about what each of the parameters does, and how it works.

If the waypoint is highlighted in purple, the boat will be sailing **to** that waypoint outside the optimal TWA range. If the waypoint is highlighted orange, performance loss minimisation is possible for that DC.

<img src="../img/manual/image102.png" alt="" width="900">

The same DCs conditioned for performance loss look like this. Notice that the performance loss is 2% less at 05:41:11 (95.3% vs 93.2%).

<img src="../img/manual/image103.png" alt="" width="900">

With **Use Performance Loss** ticked there are two Check buttons. The plain **Check** <img src="../img/icons/emblem-important-3.png" alt="" class="inline-icon" height="18"> checks the DCs exactly as the server holds them and changes nothing in the DC area. **Check PL** <img src="../img/icons/checkDCPLUpdate16.png" alt="" class="inline-icon" height="18"> works out the performance loss manoeuvres and adds the PL DCs to the DC area. It writes to the DC area only after a real change: a move, an edit, an insert, a delete, Condition, Undo or Redo. With **Use Performance Loss** off there is just the one Check button.

The **DC Editor** button <img src="../img/icons/dc-edit-table.png" alt="" class="inline-icon" height="18"> opens the DC Editor, which lists the DCs of the DC area (see [6.6 The DC Editor](0600-dc-data-table.md#66-the-dc-editor)).

#### 5.1.10.1 DC Parameters

You will find all of these on the Parameters tab.

**Check DC frequency (s):** This parameter (in seconds) decides how often additional points are plotted on the screen between each of the DCs. Waypoint **01:15:00/-172.3(87.4/-172.5)/100.0/4.3/9.6/71.3** shown below is one of these, and is 300 seconds away from the start. The waypoint name is the time that the boat will arrive, and the next values are TWA, PL, SOG, TWS and COG. The PL is the performance loss that the boat will be experiencing at that point, and TWA/COG is the TWA/COG that the boat will sail under **to** that waypoint. As the boat is sailing outside the optimal TWA range, it is coloured purple and the optimal value is added in brackets behind the TWA. In this case the **(87.4/-172.5)** represent the COG or TWA that must be set to achieve optimal TWA. The **Condition** function described later will do this interactively.

When a DC is reached, it is named in full. 07/14 01:29:52/-165.0/98.7/4.3/9.5/89.4 is the second DC that will be reached in the example shown.

**Note:** Waypoints shown in this colour are being sailed outside the optimal TWA range.

<img src="../img/manual/image106.png" alt="" width="900">

**Calculation duration (s):** This parameter (in seconds) determines how often the boat is advanced. Similar concept to the server jump. The points generated are not plotted, but are used to determine the coordinates of each waypoint, by sampling TWS and TWD after each advance and then using those numbers for the next advance.

**Use race start:** This allows the user to check DCs from the start. If checked, the checker will assume that the boat is at the start waypoint, and the time is the start time. Any DCs after that time will be processed in producing the route. If left unchecked, the start time will be now.

**Display boat position:** This is used when the boat is a long way away from the DCs of interest. It will not be plotted or considered in producing the route.

**Note:** If the boat is currently TWA 0, it means it is not moving. The only action that can be taken is to advance the clock to the first DC time, and assume that the boat will start moving on that course at that time. The start point will therefore be the current boat position, and the time of the first DC.

### 5.1.11 When SailOnline Does Not Answer

While the SailOnline server is not answering (time outs, no connection, server errors), the Feedback area does not show a line for every try. It shows one line, **Server not responding 45s elapsed**, counted up every second. If another line is written, the count carries on in a new line below it. When the server answers it shows **Server working again after 130s**. The traces are only asked for every few minutes, so they do not start or keep the count. The frame of all windows turn magenta whilst the server is not responding.

The Logger has one line when each kind of request first fails (boat position, chat rooms, boat list, traces, race list, race messages, DC list, DC set, DC delete and file download) and one when that kind works again. A DC that could not be set is still tried until it is sent. After a failed delete, and whenever the DC list is read back after a delete, AGL checks the list: a deleted DC that is still on the server is deleted again until it has gone, and Feedback says so.

## 5.2 Checking the Course

AGL can check your course and your DCs before they reach the server, and keep checking while you race. It looks for three things:

- **BBQs:** the boat running into land.
- **Missed marks:** a sea mark that will not be rounded properly.
- **The finish:** a path that does not cross the finish line clear of its end.

When it finds a problem, AGL offers one or more fixes. You choose which to apply. Nothing is changed until you press **Fix** or **Apply**.

These checks are for SOL members only. For the checks to work in real time, **In Control** must be ticked on the DC Checker tab. Leave it off if you do not want the checks to run, for example in sprint races when you are in control yourself. You can also choose which checks are made with the BBQ Checker: BBQs only, marks (which includes the finish line) only, or both.

### 5.2.1 Switching the Checks On

On the Parameters tab, under DC's (or the check boxes on the DC Checker toolbar):

- **Check for BBQ** lets the BBQ Checker look along the course and the DCs for land and offer fixes.
- **Check mark roundings** lets it also check the mark roundings, and warn when the boat is going to miss a mark.

The real-time BBQ and missed-mark messages need **In Control** to be ticked. These two boxes do not switch them on or off; they decide whether the warning comes with a suggested fix.

<img src="../img/screens/main.params-dcs-checks.png" alt="" width="350">

Each check has a look ahead, in minutes. The messages for it go out when the check finds the problem within that look ahead. The messages themselves, and when they go to your phone, are set on the Chats tab (see [8 Chats](0800-chats.md#8-chats)).

These can also be enabled and disabled on the DC Checker toolbar.

<img src="../img/screens/gfx.bbq-checker-buttons.png" alt="" width="300">

### 5.2.2 The BBQ Checker

The BBQ Checker looks at the DCs in the DC area for coastal collisions and deals with them one at a time. The BBQ Checker button <img src="../img/icons/shipwreck_48X48.png" alt="" class="inline-icon" height="18"> runs it. With **Use Performance Loss** ticked the button shows <img src="../img/icons/shipwreck_pl.png" alt="" class="inline-icon" height="18"> instead, and runs the check with performance loss.

For each collision AGL shows where it happens, for example "Potential collision after DC 0", and lists the fixes it has found. The suggested fix is ticked. You can tick another, or none, then press:

- **Fix** to make the change in the DC area.
- **Skip** to leave this collision in the DCs and go on to the next.
- **Cancel** to stop checking.

<img src="../img/screens/dlg.fix-report-two-fixes-check-boxes-apply-apply-pl-cancel.png" alt="" width="440">

A fix can set a DC to a new time, move a DC, add a DC before the collision, or give a new course.

DCs that keep almost the same course as the DC before them (within the route filter tolerance of the DC Data Table, 2 m to start with) change nothing, so the BBQ look, the BBQ Checker and the check before Set DCs leave them out, and a fix is not refused because of one.

A fix never changes the DCs inside a performance loss (PL) block on its own. The one DC of a PL block it may move is the entry DC, and then the rest of the block moves with it, keeping its spacing and values. Where the collision depends on the server firing a DC a second or two early, the heading says so ("with 1 s early server hop") and the fixes allow for it.

If the boat's present course runs into land, AGL offers a turn to port or to starboard that clears it, with the course and the number of degrees.

<img src="../img/screens/dlg.land-on-the-boats-own-course.png" alt="" width="387">

AGL also makes a png of the collision to send to Telegram, and will show the potential solutions in the graphics window. An example is shown below.

<img src="../img/screens/BBQ_TG.png" alt="" width="450">

If there is nothing AGL can do, it says so, and you must correct the DCs yourself.

<img src="../img/screens/dlg.land-found-no-fix-possible.png" alt="" width="387">

<img src="../img/screens/dlg.no-course-clears-the-land.png" alt="" width="387">

When every collision has been dealt with, AGL reports how many fixes were made and how many collisions were skipped. **Undo** in the graphics steps back through the fixes. If there was nothing to fix, you see:

<img src="../img/screens/dlg.no-coastal-collisions-found.png" alt="" width="387">

AGL may need a moment before it can check. If a server DC is about to fire and will change the course, it waits for it and then checks again.

<img src="../img/screens/dlg.a-server-dc-is-about-to-fire.png" alt="" width="696">

### 5.2.3 Missed Marks

AGL follows the course through the DCs and warns when the boat is going to miss a sea mark. Land marks are ignored as the BBQ checker handles them. The message names the mark, the time, and the reason. The reasons include:

- a DC is firing too early,
- a DC turns the wrong way round the mark,
- a later DC will unround the mark,
- the path passes too close to the mark, or on the wrong side,
- no DC turns the boat after the mark.

<img src="../img/screens/dlg.mark-the-rounding-dc-fires-too-early.png" alt="" width="606">

Where the miss can be mended by moving DCs or by changing course, AGL offers the fix, with where the boat will pass the mark if you apply it.

<img src="../img/screens/dlg.mark-a-dc-turns-the-wrong-way-round-it.png" alt="" width="754">

If it cannot be mended that way, AGL says so.

<img src="../img/screens/dlg.mark-a-dc-will-unround-it-no-fix.png" alt="" width="606">

The graphics zooms to the problem area and shows the potential solutions. png images are made and sent to Telegram if Missed Marks is enabled.

### 5.2.4 The Finish

For the finish line the path has to cross the line clear of its end. A path that crosses beyond the end of the line is reported in the same way as a missed mark. The BBQ Checker and the check before Set DCs follow the DCs past the last DC by the **Mark lookahead**, so a crossing just after the last DC is found. If the finish is not reached by the path, the Logger says so. A new route to the line is not offered when it would need a DC more than the Mark lookahead after the last DC. AGL offers a new route to the line, or a pivot route to the mark, when it can find one.

<img src="../img/screens/dlg.finish-a-new-route-to-the-line-is-offered.png" alt="" width="660">

<img src="../img/screens/dlg.finish-a-pivot-route-to-the-mark-is-offered.png" alt="" width="660">

If the direct course to the line is outside maxVMG, AGL may stay on the present tack and turn later, and say so.

Once again, the graphics zooms to the problem area and creates a png for Telegram.

<img src="../img/screens/FINISH_TG.png" alt="" width="450">

### 5.2.5 Suggestions While You Race

While you race, AGL runs the checks itself and shows a suggestion window when it finds a problem. The window has the same fixes, with **Apply**, **Apply (PL)** and **Dismiss**.

<img src="../img/screens/dlg.live-suggestion-window-check-boxes-apply-apply-pl-dismiss.png" alt="" width="440">

If you do not answer, the suggestion can go to your phone as well, by Pushover or Telegram. With Telegram it arrives with **Apply** and **Dismiss** buttons, so you can answer from the phone. See [8 Chats](0800-chats.md#8-chats) for how to set that up.
<img src="../img/screens/tg.suggestion.png" alt="" width = "500"> 

If you hit **Apply**, the command is sent to AGL to execute. AGL will then update the message with the status of the boat after the **Apply**.

<img src="../img/screens/tg.apply.png" alt="" width = "500">

### 5.2.6 DCs Not Yet Set

If there are DCs in the DC area that are not on the server, AGL can ask whether to set them now.

<img src="../img/screens/dlg.set-dcs-the-dc-area-differs-from-the-server.png" alt="" width="411">

## 5.3 View

This section covers moving around the graphics, copying positions from them, and choosing what they show.

### 5.3.1 Moving Around the Graphics

#### 5.3.1.1 Zoom and Pan

The zoom function is only enabled by the use of a mouse with a wheel (on its back, not underneath). Scrolling the mouse wheel zooms in and out. Pan is achieved by holding the left mouse button down, and dragging to the desired location.

#### 5.3.1.2 Mouse Click

A **Shift + left** mouse click copies the current mouse coordinates to the paste buffer in the same format as the SOL client, that is

*38.605778,-9.485908*

A plain left click no longer copies the coordinates.

#### 5.3.1.3 The Graphics Window

The graphics window opens at the size and place it had the last time, on whichever screen it was, and maximised if it was. Each race folder keeps its own. If less than half of that place is on a connected screen, for example because a screen has been unplugged, it opens in the default place. There is nothing to set.


### 5.3.2 View Options

The <img src="../img/icons/view-options-eye-blue-48.png" alt="" class="inline-icon" height="18"> button on the graphics toolbar opens the View Options form. It stays open while you work, so you can switch things on and off and watch the graphics change. **Close** closes it.

<img src="../img/screens/gfx.view-options.png" alt="" width="364">

#### 5.3.2.1 View

Each check box switches one thing on or off in the graphics.

- **Predictor** shows the predictor line.
- **Show weather** turns all the weather layers off and on together: the wind barbs, wind speed numbers, isotachs and isobars (with their numbers and the H and L marks). It is ticked to start with and is kept for the race. The ticks of the layers are not changed, so ticking **Show weather** again brings back only what was showing before. While it is not ticked the layer ticks and **Isobar spacing** are greyed. The Show / Hide weather button on the graphics toolbar is the same setting.
- **Weather fronts** (members only) shows the estimated weather fronts (see [5.3.6 Estimated Weather Fronts](0500-using-agl.md#536-estimated-weather-fronts)). It is greyed while **Show weather** is not ticked, or while **Include pressure (PRMSL)** or **Weather fronts** is not ticked on the Parameters tab (see [3.9 Weather (GRIB)](0300-configuration.md#39-weather-grib)).
- **Grib slider bar** shows or hides the grib slider bar (see [5.3.5 The Grib Slider Bar](0500-using-agl.md#535-the-grib-slider-bar)). Hiding it puts the weather back to now. It is kept for the race.
- **Wind barbs** shows the wind barbs.
- **Wind speed** shows the wind speed numbers.
- **Isotachs** shows lines of equal wind speed.
- **Isobars** shows lines of equal pressure, with their numbers and the H and L marks. **Isobar spacing (hPa)** sets the pressure between the lines, from 1 to 50.
- **Race DC Trace** shows the DCs that have fired in this race (see [5.3.3.3 Race DC Trace](0500-using-agl.md#5333-race-dc-trace)).
- **Labels** shows the DC labels, set up in [5.3.2.3 DC Labels](0500-using-agl.md#5323-dc-labels).
- **Fill land polygons** fills the land shapes.

The display below shows AIS boats and their traces (set on the AIS form), and the predictor line. The number beneath each AIS boat is their current position. The four numbers below your own boat are position, TWA, SOG and performance loss.

<img src="../img/manual/image120.png" alt="" width="900">

Also, if your boat is in the AIS list, it will be shown in black in the position that it was when all the other AIS boats were updated. This is the actual position of your boat relative to the others shown on the screen.

<img src="../img/manual/image121.png" alt="" width="900">

**Wind barb size and spacing:** the **Wind barbs** box sets how big the barbs are (**Barb size**, 10 to 300 pixels) and how far apart they are (**Barb spacing**, 20 to 1000 pixels). The **-** and **+** buttons make the value 1.1 times smaller or larger with each click, or you can type a value. The graphics change at once, and the values are saved. They are also on the Parameters tab (see [3.10 Graphics](0300-configuration.md#310-graphics)).

**Other boats:** a boat that has finished the race is drawn as a small grey dot at its last position, with no name. The boats that are named (the AIS list, or **Show other boat names**) show their ranking in brackets under the name. Hold the mouse over any boat to see its details, and its trace is drawn as a line in the colour of its name until the mouse moves away.

#### 5.3.2.2 Graphics Font

**Font -** decreases the graphics font size by 1 and **Font +** increases it by 1. The current size is shown beside the buttons.

#### 5.3.2.3 DC Labels

This sets what is written on each DC label in the graphics.

- Tick a field to show it: **Date**, **TWA**, **PL**, **SOG**, **TWS** and **COG**.
- The arrows move a field up or down. From top to bottom in the list is left to right on the label.
- The **Date** group chooses which parts of the date are shown. If a part is ticked it is shown at every point; if it is not ticked it is shown only where it changes. The parts are **Year**, **Month**, **Day** and **Time HH:MM:SS**.
- **Second line: waypoint and command with its value** adds a second line to the label with the waypoint and the command and its value.

The **PL** field shows the performance loss the boat arrives at the DC with and, in brackets, the performance loss after the turn, for example 97.4 (95.7). The labels of PL DCs are grey.

### 5.3.3 Traces

Whenever you check, change or set the DCs, AGL draws the result in the graphics as a trace. The **Traces** button on the graphics toolbar opens the Traces form, where you choose which traces to show.

#### 5.3.3.1 The Traces Form

<img src="../img/screens/gfx.traces.png" alt="" width="450">

- The bold first row is the **current** trace, the latest thing done. It has a **Show** tick like the others. It is ticked again for every new current trace, so it is never left hidden by mistake. Untick it to look at an earlier trace more closely. Unticking it also hides the points and labels (the name or DC number, and the command) that belong to it, and ticking it brings them back.
- The other rows are earlier traces. Tick **Show** to compare them with the current one. **Event** says what was done, and **Time (UTC)** when. **Set** is the time of a Set. **Colour** is the colour of the trace.
- **Text** shows the labels on the trace. When it is ticked the labels show the fields chosen in [5.3.2.3 DC Labels](0500-using-agl.md#5323-dc-labels), and when it is not ticked they show only the times.
- Each trace keeps the red BBQ dots found for it. When several traces are shown, each has its own dots, and a trace that is not shown has no dots. The current trace shows the dots of the last BBQ check. Sets read back from the database have no dots.
- **Show the ticked traces with the current one** switches the compared traces on and off. It does not affect the current trace.
- **Reset** removes all the traces except the current one and the Sets. **Clear** removes the traces that are ticked **Show**. The current trace always stays. Click a row to select it (it is highlighted, one row at a time, and stays selected when the list refreshes).
- **Export GPX...** saves the selected trace as a GPX file in the race folder, named "Trace &lt;race&gt; &lt;event&gt; &lt;time&gt;.gpx". Any trace in the list can be exported. A trace with DCs is written as one route, with the DC number as the name of each point, and only the DCs. A trace with no DCs (waypoints, VMG waypoints and the like) is written as one route with every point of its line: a point keeps its waypoint name where it has one and is otherwise numbered, and the time and the boat values (TWA, TWS, COG, SOG and PL) are included where the trace has them. A trace with nothing to write says so.

The **Show** ticks of this form change only the traces. The active route, and the routes ticked **Show** on the Routes and Waypoints form, stay on the chart, and a route being edited is drawn on top of the traces. A route that is neither active nor ticked **Show** is seen only as a trace.

A trace is made only for what you do: Send, an edit (Move, Change Sign, Condition, Delete, Insert, or an edit in the DC Editor), Undo or Redo, a Check or BBQ check, and a Set. A check that AGL makes by itself is shown only while it is the last thing done, and goes as soon as you make a real trace. A Set that AGL makes by itself (Condition DCs after new weather, or Set Anyway) is labelled **Set AGL**; a Set you make is labelled **Set**.

Each trace starts at the boat as it was when the trace was made, marked with a boat icon (port or starboard, like the other boats). The current trace starts at the boat's live position and has no icon.

#### 5.3.3.2 Stored Sets

Every Set you make is kept with the race: for each DC its position, the wind, the speed, the PL, and the boat. The **Stored Sets...** button on the Traces form opens the Stored Sets form.

<img src="../img/screens/gfx.stored-sets.png" alt="" width="700">

- Tick the **Selected** boxes of the Sets you want (drag down the column to tick several), and press **Show selected** to draw them as traces.
- Click a Set to see its DCs. The table shows the Value in degrees and Lat and Lon in degrees, minutes and seconds.
- **Export GPX** writes the selected Sets to a GPX file, one route for each Set. AGL can read the file again. Each DC keeps the id the server gave it, and the file carries it as `agl:serverId` in the extensions and as `id N` in the description. A DC the server has not listed yet has no id until the next list; Sets made before this version have none unless they are the newest Set and their DCs are still on the server.
- **Delete** deletes the selected Sets, after asking. **Clear Selected** unticks them, and **Clear All** unticks every Set.

<img src="../img/screens/dlg.stored-sets-delete-the-selected-sets.png" alt="" width="300">

A Set made before positions were kept has none, and AGL says so. A DC without a kept position is left out of the drawing.

The Sets are kept in the race database, `db/dc_<race id>.db`, in the race folder. There is one file for each race, so Sets from one race never show in another. Only the Sets are kept between sessions. The file is not cleaned up automatically, and it can be deleted after the race.

#### 5.3.3.3 Race DC Trace

Tick **Race DC Trace** in [5.3.2 View Options](0500-using-agl.md#532-view-options) to see the DCs that have fired in this race. Each is a dark red dot with its time in UTC. The DCs that fired in earlier races of the same name are orange dots with no label. The record is kept in the hub with the race. Use **Info** on the right click menu to read the details of a dot.

<img src="../img/screens/gfx.race-dc-trace.png" alt="" width="600">

A DC that fires while a Set is being sent (a Set can take minutes) is recorded once the Set has finished, placed from the boat's own updates. A DC that the Set deletes from the server is never recorded as fired.

#### 5.3.3.4 Boat Traces

The traces of the AIS boats and of your own boat are kept for the whole race, in `db/traces_<race id>.db` in the race folder. The server cuts the old part of long traces, but AGL keeps what it has had, and adds what the server sends each time it loads the traces. The whole trace is drawn, also after AGL has been closed and started again. A stretch with no points, because AGL was off and the server had already cut it, is drawn as a gap and filled in when the server's traces arrive. At the haulback (the hour before the start, when the server sends clean traces) AGL clears the traces it had kept, so the traces build up from the start line and nothing from before the start is shown. The record is for viewing only. It can be deleted after the race.

### 5.3.4 The AIS Form

The AIS boats are the boats AGL draws with a name and a trace, and sends in the NMEA feed. Two buttons on the graphics toolbar, after the **Traces** button, deal with them. The AIS boats button <img src="../img/icons/ais16.png" alt="" class="inline-icon" height="18"> (it shows <img src="../img/icons/ais-off.png" alt="" class="inline-icon" height="18"> while the AIS boats are off) switches the AIS boats on and off (switching them off also switches their traces off). The AIS form button <img src="../img/icons/ais-config.png" alt="" class="inline-icon" height="18"> opens the AIS form, which is not modal and keeps its position and size for each race.

<img src="../img/screens/gfx.ais-form.png" alt="" width="350">

The **Show** box holds:

- **AIS boats** shows the boats in the AIS list.
- **AIS traces** shows the traces of the AIS boats.
- **Show other boat names** shows the names of the boats that are not in the AIS list. The boats in the AIS list always show their names.
- **Show other boats** is ticked to start with. Unticked, only the AIS boats and your own boat are drawn; ticked, every boat is drawn.

The **Boats** box lists the boats of the race with **Posn**, **Name** and an **AIS** tick. The **Filter** box shows only the boats whose name contains the text you type, in upper or lower case, as you type. Ticking a boat adds it to the AIS list and unticking it takes it off. Your own boat is always ticked. The AIS names are in bold. The tick is the same list as on the Leaderboard tab (see [5.7 The Leaderboard Tab](0500-using-agl.md#57-the-leaderboard-tab)), so a change in one shows in the other.

Double-click a boat row (not the AIS tick), or right-click it and choose **Centre**, to move the graphics so that the boat is in the middle. The zoom is kept. On your own boat it centres on your boat.

### 5.3.5 The Grib Slider Bar

The grib slider bar is a second toolbar under the graphics toolbar. It can be torn off, like the toolbar. It shows the weather, and a boat on each trace, at a time you choose. All times are UTC. It is shown to start with. Untick **Grib slider bar** in [5.3.2 View Options](0500-using-agl.md#532-view-options) to hide it; the weather then goes back to now. The setting is kept for the race.
<img src="../img/screens/gfx.grib-time-bar.png" alt="" width="900">

- The **slider** has a red mark for each grib frame, a mark for each day and a blue mark for now. Click or drag it to choose the time. The readout beside it says how far the weather runs, when it was issued, the chosen time and the hours from now.
- **Frame** lists the times of the frames. Choose one to go to it.
- **Play / pause** moves the time forward, one step of **Use ... steps** (from 10 minutes to 24 hours) every second. Boats, slider and weather are redrawn at half the graphics frame rate, so a slow computer moves in bigger jumps at the same speed. Play pauses by itself when the boat reaches the end of the last trace it travels on, and the boat stays at the end; it does not pause if it was started beyond that end.
- The buttons **|◀**, **◀◀**, **▶▶** and **▶|** go back to now (the weather follows the clock again), back one step, forward one step and to the end of the weather.
- **Range** limits the slider to 1, 3, 7 or 14 days, or **All**.
- **Follow boat** pans the chart so that the boat stays at the same place on the screen while a time is chosen. A boat that is on the screen when you tick it is held where it is, and one that is off the screen is brought to the middle. If you drag or zoom the chart, the boat is held at its new place. It follows the current trace. Before the trace starts or after it ends the chart stays still. The tick is greyed when no shown trace has times. Going back to now with **Follow boat** ticked also moves the chart so that the real boat is at the place where the followed boat was held.
- **Show values** writes four lines below each boat: the date (UTC), the TWA in degrees (negative is port), and the SOG and TWS in knots. They are the values of the trace leg the boat is on, and a minus sign means the trace has no value there.

<img src="../img/screens/gfx.grib-slider-boat.png" alt="" width="900">



A boat is put on each shown trace at the chosen time. There is none on a trace that does not cover that time. The weather is drawn at the chosen time. While the bar plays, or the slider is dragged, the isobars and isotachs are drawn a little coarser so that they keep up when zoomed out, and the weather is drawn without holding up the rest of the window. They are drawn fully again when you stop. The qtVlm toolbar icons are not updated while the bar plays and catch up within a couple of seconds of pausing.

The step, the range, **Follow boat** and **Show values** are kept between sessions. The time itself is not: the bar starts at now. **Set Grib Date** in the right click menu moves the weather in the same way.

### 5.3.6 Estimated Weather Fronts

Members see estimated weather fronts on the graphics, with the weather of the grib time (the grib slider bar and **Set Grib Date** move them). A **cold front** is a blue line with blue triangles on the side it moves toward (the warm air), a **warm front** is a red line with red half circles on the side it moves toward (the cold air), and a **stationary front** is a purple line with triangles and half circles alternating. Occluded fronts are not shown.

<img src="../img/screens/gfx.fronts.png" alt="" width="900">

The fronts are estimates. AGL does not read them from a forecast chart. It works them out from two NOAA fields it fetches for every frame: the air temperature at 850 hPa (about 1,500 m up, above the friction layer and the day and night swing of the surface) and the wind at 10 m.

1. The temperature is smoothed (over about 100 km) so that small features do not make fronts.
2. A front is where the temperature changes fastest across the map. AGL finds the line along which the temperature change is steepest and keeps only the parts where the change is at least about 1.7 degrees in 100 km.
3. Short pieces (under about 600 km) are dropped.
4. Each piece is named from the 10 m wind across it. Wind blowing across the line from the cold side to the warm side means the cold air is advancing, a cold front. Wind blowing the other way means a warm front. Where the wind across the line is weak the front is stationary.
5. The fronts are worked out for the time shown. AGL blends the temperature of the two weather frames either side of that time (in 30 minute steps) and uses the wind of that time, so the fronts move smoothly as the grib slider bar plays. They are worked out in the background, so the old fronts stay on the chart for a moment until the new ones are ready. Where the weather changes from one grid to another (0.25 degree to 1 degree, and the CFS frames), or the frames are more than 12 hours apart, the nearest frame is used, so the fronts can step at those points.

Occluded fronts and troughs are not found, a weak front can be missed, and fronts can appear over land and in the tropics that a forecaster would not draw.

**Weather fronts** is ticked in two places: on the Parameters tab (see [3.9 Weather (GRIB)](0300-configuration.md#39-weather-grib)), which decides whether the temperature is fetched at all, and in View Options, which shows or hides the fronts. The fronts need **Include pressure (PRMSL)** ticked. The temperature is a small separate request to NOAA beside the wind one. It is kept in a file of its own for each cycle in the NOAA grib folder (the NOAA file name with NOAA changed to FRT, for example GFS_FRT_..._0p25.grb2) and read from there after a restart, so only the frames that are missing are fetched. Kept files older than 3 days are deleted.


## 5.4 OpenGL Graphics Specific Commands

The OpenGL Engine has several keyboard commands that are specific to the OpenGL Engine only.

**R** – Refreshes the screen

**F** – Fits the displayed data to the screen

**B** – Centres the display on the boat

**C** – Starts the course setter (see [5.4.3 Setting a Course](0500-using-agl.md#543-setting-a-course))

**W** – Clears the traces, the DC points and the routes that are not active (the same as **Clear** on the right click menu)

### 5.4.1 Toolbar Icons

The graphics toolbar has these buttons, from the left.

The <img src="../img/icons/agl.png" alt="" class="inline-icon" height="18"> button pops the AGL window to the top.

The <img src="../img/icons/boat-data-table.png" alt="" class="inline-icon" height="18"> pops the boat data table.

The <img src="../img/icons/polar.png" alt="" class="inline-icon" height="18"> launches the alternative polar file chooser.

The <img src="../img/icons/show_boat_polar.png" alt="" class="inline-icon" height="18"> opens the polar diagram.

The <img src="../img/icons/selection.png" alt="" class="inline-icon" height="18"> creates a subset of the current grib. The file will be placed in the grib folder with the prefix SUB\_. The message below pops up when the creation of the subset is complete.

<img src="../img/screens/dlg.subset-grib-written.png" alt="" width="379">

The <img src="../img/icons/folder-yellow_open.png" alt="" class="inline-icon" height="18"> button drops a list of the routes of the race, with the active one ticked. The route you click becomes the active route (see [5.5.2 The Active Route](0500-using-agl.md#552-the-active-route)).

The <img src="../img/icons/set_wp_date.png" alt="" class="inline-icon" height="18"> sets the grib date to the date of a waypoint, as **Set Grib Date** does on the right click menu.

The <img src="../img/icons/go-next.png" alt="" class="inline-icon" height="18"> applies the current DC list. Greyed out if no changes have been made.

The <img src="../img/icons/arrow-refresh.png" alt="" class="inline-icon" height="18"> reloads the DCs from the server.

The <img src="../img/icons/dc-edit-table.png" alt="" class="inline-icon" height="18"> opens the DC Editor, the <img src="../img/icons/emblem-important-3.png" alt="" class="inline-icon" height="18"> checks the DCs, and with **Use Performance Loss** ticked the <img src="../img/icons/checkDCPLUpdate16.png" alt="" class="inline-icon" height="18"> checks them with performance loss. The <img src="../img/icons/shipwreck_48X48.png" alt="" class="inline-icon" height="18"> runs the BBQ Checker (<img src="../img/icons/shipwreck_pl.png" alt="" class="inline-icon" height="18"> with performance loss). See [5.1.10 Check DCs Button](0500-using-agl.md#5110-check-dcs-button) and [5.2.2 The BBQ Checker](0500-using-agl.md#522-the-bbq-checker).

The <img src="../img/icons/wheel.png" alt="" class="inline-icon" height="18"> starts the course setter (see [5.4.3 Setting a Course](0500-using-agl.md#543-setting-a-course)).

The <img src="../img/icons/kgpg_edit.png" alt="" class="inline-icon" height="18"> conditions a DC, the <img src="../img/icons/ConditionAll.png" alt="" class="inline-icon" height="18"> conditions all the DCs, and the <img src="../img/icons/maxVMG.png" alt="" class="inline-icon" height="18"> sets a DC to max VMG. See [5.4.4 Conditioning DCs](0500-using-agl.md#544-conditioning-dcs).

The <img src="../img/icons/filter.png" alt="" class="inline-icon" height="18"> shows the active route with any redundant waypoints left out, using a filter tolerance. It changes nothing. The next <img src="../img/icons/document-save-5.png" alt="" class="inline-icon" height="18"> does the same, and then takes the redundant waypoints out of the active route.

The <img src="../img/icons/view-options-eye-blue-48.png" alt="" class="inline-icon" height="18"> button opens the View Options form, where the predictor line, the weather layers and fronts, the grib slider bar, wind barbs, race DC trace, DC labels, land fill and the graphics font are set. See [5.3.2 View Options](0500-using-agl.md#532-view-options).

The next button, **Show weather** <img src="../img/icons/showGrib.png" alt="" class="inline-icon" height="18"> / **Hide weather** <img src="../img/icons/hideGrib.png" alt="" class="inline-icon" height="18">, turns all the weather layers off and on, as the **Show weather** tick of View Options does (the two stay in step). Its icon shows what a click does: a crossed-out map while the weather is shown (Hide weather), a plain map while it is hidden (Show weather).

The <img src="../img/icons/zoom-plus.png" alt="" class="inline-icon" height="18"> and <img src="../img/icons/zoom-minus.png" alt="" class="inline-icon" height="18"> buttons zoom in and out about the middle of the graphics view, by the **Zoom step** set on the Parameters tab. The <img src="../img/icons/zoom-fit-best.png" alt="" class="inline-icon" height="18"> fits the view to the trace of the last check, and the <img src="../img/icons/zoom-reset.png" alt="" class="inline-icon" height="18"> fits it to the race area (the pink box).

The button <img src="../img/icons/trace-on-off.png" alt="" class="inline-icon" height="18"> to the left of **Traces** takes off every **Show** tick in the Traces form, the current trace included, and turns grey. Pressed again it puts the same ticks back. A new trace made while they are off is shown as usual. **Clear** (and **W**) or a change of boat forgets the held ticks.

The **Traces** button opens the Traces form (see [5.3.3 Traces](0500-using-agl.md#533-traces)).

The AIS boats button <img src="../img/icons/ais16.png" alt="" class="inline-icon" height="18"> and the AIS form button <img src="../img/icons/ais-config.png" alt="" class="inline-icon" height="18">, after the **Traces** button, are described in [5.3.4 The AIS Form](0500-using-agl.md#534-the-ais-form). The grib slider bar has its own toolbar (see [5.3.5 The Grib Slider Bar](0500-using-agl.md#535-the-grib-slider-bar)).

The <img src="../img/icons/DCtrace.png" alt="" class="inline-icon" height="18"> button turns the grey DC trace on and off. See [6.3.1 How it works](0600-dc-data-table.md#631-how-it-works).

The <img src="../img/icons/edit-dc.png" alt="" class="inline-icon" height="18"> toggles between working with DCs and waypoints.

The <img src="../img/icons/edit-undo-8.png" alt="" class="inline-icon" height="18"> undoes DC and waypoint edits one at a time, and the same icon turned over puts the edit back.

The **Routes** button opens the Routes and Waypoints form (see [5.5.1 The Routes and Waypoints Form](0500-using-agl.md#551-the-routes-and-waypoints-form)).

The <img src="../img/icons/waypoint-icon-ok-v.png" alt="" class="inline-icon" height="18"> computes waypoints and DCs into a route using maxVMG for waypoints.

The <img src="../img/icons/waypoint-icon16-vmc.png" alt="" class="inline-icon" height="18"> computes waypoints and DCs into a route using maxVMC for waypoints.

The <img src="../img/icons/convert-vmg-waypoint-to-dc.png" alt="" class="inline-icon" height="18"> converts waypoints and DCs into DCs only using maxVMG for waypoints.

The toolbars can also be undocked and re-docked by clicking and holding the grey stippled area of the toolbar next to the first icon as shown below.

<img src="../img/manual/image130.png" alt="" width="100">

Undocked toolbars are shown below

<img src="../img/screens/gfx.undocked-toolbar.png" alt="">

### 5.4.2 The Right Click Menu

A mouse right click in the graphics window will invoke a quick menu of options. The items shown depend on what is on the chart and on whether you are working on DCs or on waypoints.

<img src="../img/screens/gfx.popup-dc-edit.png" alt="" width="110"> <img src="../img/screens/gfx.popup-route.png" alt="" width="110"> <img src="../img/screens/gfx.popup-none.png" alt="" width="110">

*The menu with DCs Active, Routes Active and Neither Active.*

Some items are always shown: Steer, Tack, Gybe, Max Up, Max Down, Set Grib Date, VMG, Undo, Redo, Centre Boat, Fit Screen, Info, Clear and Cancel. **Set DC Active / Set WP Active** and **Switch CMD** are shown only when a DC trace is on the chart. With no DC trace on the chart the **DC Edit** button <img src="../img/icons/dc-edit-table.png" alt="" class="inline-icon" height="18"> is greyed.

The other items depend on what you are working on. A dash means the item is not shown, and "greyed" means it is shown but cannot be chosen.

| **Item**       | DCs Active | Routes Active | Neither Active |
|----------------|:--:|:--:|:--:|
| Set Active     | –  | ✓  | greyed |
| New            | –  | ✓  | ✓  |
| Add            | –  | ✓  | greyed |
| Remove         | –  | ✓  | greyed |
| Edit           | –  | ✓  | greyed |
| Follow (members) | – | ✓ | greyed |
| Insert         | ✓ (DCs) | ✓ | greyed |
| Move           | ✓ (DCs) | ✓ | greyed |
| Delete         | ✓ (DCs) | ✓ | greyed |
| Switch Sign, Condition, Condition All, maxVMG | ✓ | – | – |
| WP On/Off | – | ✓ | greyed |

**Switch CMD** can be chosen when DCs are Active or there is an active route. The active route always shows its waypoints.

<img src="../img/icons/wheel.png" alt="" class="inline-icon" height="18"> **Steer:** Invokes Setting a Course

**Tack:** Will tack the boat onto the opposite tack at max VMG. Pops a confirmation window showing the commands and includes performance loss minimisation. On selecting OK, the command is executed immediately.

<img src="../img/screens/dlg.tack-to-maxvmg-the-commands-to-be-set.png" alt="" width="429">

**Gybe:** Will gybe the boat onto the opposite tack at max VMG. Pops a confirmation window showing the commands and includes performance loss minimisation. On selecting OK, the command is executed immediately.

<img src="../img/screens/dlg.gybe-to-maxvmg-the-commands-to-be-set.png" alt="" width="434">

**Max Up:** Will set the boat at max VMG upwind on the same tack. Pops a confirmation window showing the commands and includes performance loss minimisation. On selecting OK, the command is executed immediately.

**Max Down:** Will set the boat at max VMG downwind on the same tack. Pops a confirmation window showing the commands and includes performance loss minimisation. On selecting OK, the command is executed immediately.

<img src="../img/icons/set_wp_date.png" alt="" class="inline-icon" height="18"> **Set Grib Date:** Sets the boat at the selected waypoint and updates the isotachs and wind barbs to that time

<img src="../img/icons/edit-dc.png" alt="" class="inline-icon" height="18"> **Set DC Active / Set WP Active:** Toggles between working on DCs and waypoints

**Set Active** (no icon), <img src="../img/icons/add-wp.png" alt="" class="inline-icon" height="18"> **New**, <img src="../img/icons/increase.png" alt="" class="inline-icon" height="18"> **Add**, <img src="../img/icons/Insert_Vertex.png" alt="" class="inline-icon" height="18"> **Insert**, <img src="../img/icons/Follow.png" alt="" class="inline-icon" height="18"> **Follow**, <img src="../img/icons/move_wp.png" alt="" class="inline-icon" height="18"> **Move**, <img src="../img/icons/edit-5.png" alt="" class="inline-icon" height="18"> **Edit**, <img src="../img/icons/go-next-red.png" alt="" class="inline-icon" height="18"> **Remove** and <img src="../img/icons/delete.png" alt="" class="inline-icon" height="18"> **Delete** work on waypoints and routes. They are described in [5.5.3 Editing Waypoints on the Graphics](0500-using-agl.md#553-editing-waypoints-on-the-graphics) and [5.5.4 Follow](0500-using-agl.md#554-follow).

With DCs Active, **Insert**, **Move** and **Delete** work on DCs instead. Follow the prompts in the top right corner. Note with DCs:

1.  If the DC type is TWA, the move will not set the twa to outside the optimal maxVMG range

2.  If the DC is moved over land, it will be moved back so as not to BBQ

3.  A DC inside a PL block is not moved on its own. The entry DC of the block carries the DC's number, and moving it moves the whole block. The PL DCs and the exit DC are labelled PL and cannot be picked.

**Switch Sign:** Shown with DCs Active. It switches the sign on a TWA DC. Follow the prompts in the top right corner

**WP On/Off:** Shown with Routes Active. Choose it, click the waypoint, and click again to confirm: the waypoint is switched off (marked passed, with a ! before its name) or on again.

**Switch CMD:** DC only. Toggles CC and TWA and updates value accordingly. Follow the prompts in the top right corner.

<img src="../img/icons/waypoint-icon-ok-v.png" alt="" class="inline-icon" height="18"> **VMG:** Computes waypoints and DCs into a route using maxVMG for waypoints, as the toolbar button does.

<img src="../img/icons/kgpg_edit.png" alt="" class="inline-icon" height="18"> **Condition:** Conditions DCs that are outside optimal VMG range to the optimal VMG

<img src="../img/icons/ConditionAll.png" alt="" class="inline-icon" height="18"> **Condition All:** DC only. Conditions all the DCs that are outside the optimal VMG range to the optimal VMG.

<img src="../img/icons/maxVMG.png" alt="" class="inline-icon" height="18"> **maxVMG:** DC only. Sets the selected DC value to the max VMG.

<img src="../img/icons/edit-undo-8.png" alt="" class="inline-icon" height="18"> **Undo:** Undoes the last DC or waypoint edit. The number of edits that can be undone is shown in brackets.

<img src="../img/icons/edit-undo-8.png" alt="" class="inline-icon" style="transform: scaleX(-1);" height="18"> **Redo:** Puts back the edit that was undone.

<img src="../img/icons/Boat_16.png" alt="" class="inline-icon" height="18"> **Centre Boat:** Centres the screen on the boat

<img src="../img/icons/zoom-fit-best.png" alt="" class="inline-icon" height="18"> **Fit Screen:** Fits the screen to the current waypoint/DC plot extents

<img src="../img/icons/info.png" alt="" class="inline-icon" height="18"> **Info:** Shows the details of a DC. Choose **Info**, then click any DC: in the DC area, on the DC trace, on a trace you are showing (a stored Set too), or a dot of the Race DC Trace. A box beside it lists the DC's title (a dot is titled "Race <race id> DC (fired)"), Lat and Lon, the time in UTC, CMD and its value in degrees, TWA, TWS, TWD, COG, SOG and PL (and the PL on arrival), whether it is a PL DC, and for a stored Set the time it was set. Click another DC to see it. The box stays until you right click (or Ctrl + click).

<img src="../img/screens/gfx.info-box.png" alt="" width="450">

**Clear:** Takes the traces, the DC points and the routes that are not active off the chart, so you can start with a clean view. The active route stays. Routes that are shown from the hub are switched off, and the Routes form follows. The wind, the map and the Race DC Trace dots stay. Nothing is deleted, and the next check draws again. The **W** key does the same. The traces are hidden, not deleted: each stays in the Traces form with **Show** cleared, and ticking **Show** brings it back.

<img src="../img/icons/sailboat.png" alt="" class="inline-icon" height="18"> **Sim:** Starts the Simulator, or restarts it if it is already running. Left click where the boat is to start. Members only. See [9.1 Starting and Stopping the Simulator](0900-simulator.md#91-starting-and-stopping-the-simulator).

When the Simulator is running, an additional item, **Move Mark**, is added to the popup menu. The one on the left is for waypoints and the one on the right is for DCs.

<img src="../img/screens/gfx.popup-sim-wp.png" alt="" width="105"> <img src="../img/screens/gfx.popup-sim-dc.png" alt="" width="106">

<img src="../img/icons/mark.png" alt="" class="inline-icon" height="18"> **Move Mark:** Moves a mark of the course while the Simulator is running, to test a missed mark or the finish line. The real race information is not changed. See [9.4 Marks and the Finish](0900-simulator.md#94-marks-and-the-finish).

### 5.4.3 Setting a Course <img src="../img/icons/wheel.png" alt="" class="inline-icon" height="24">

The course setter is invoked with the letter C. Move the mouse until the desired course is found and left click with the mouse.

<img src="../img/manual/image142.png" alt="" width="900">

The mouse click pops the setter form.

<img src="../img/screens/gfx.course-values.png" alt="" width="255">

The radio buttons toggle between TWA and CC commands. The required value can also be entered manually. <img src="../img/icons/dialog-apply.png" alt="" class="inline-icon" height="18"> applies the command and sets the course immediately. <img src="../img/icons/delete.png" alt="" class="inline-icon" height="18"> aborts and cancels the command.

### 5.4.4 Conditioning DCs <img src="../img/icons/kgpg_edit.png" alt="" class="inline-icon" height="24">

If some DCs show up as purple, they can be fixed using the **Condition** or **Condition All** option.

<img src="../img/manual/image151.png" alt="" width="389">

Select the DC to condition and follow the prompts in the top right corner. The DC will then be conditioned.

<img src="../img/manual/image152.png" alt="" width="404">

Continue until no DCs are left purple.

### 5.4.5 Danger Point

The DC Checker has been enhanced to include the danger point, inside which the execution of a round has the risk of failing. The boat may execute the rounding any time from the danger mark to the main DC. The danger mark is a scalable (10 m across) mark that is shown just before the main DC. This is shown below as the unlabelled cross.

<img src="../img/manual/image153.png" alt="" width="597">

### 5.4.6 AIS Buttons <img src="../img/icons/ais16.png" alt="" class="inline-icon" height="24">

The AIS boats button <img src="../img/icons/ais16.png" alt="" class="inline-icon" height="18"> and the AIS form button <img src="../img/icons/ais-config.png" alt="" class="inline-icon" height="18"> on the graphics toolbar switch the AIS boats on and off and open the AIS form (see [5.3.4 The AIS Form](0500-using-agl.md#534-the-ais-form)). The AIS boat list button and the AIS Boat Chooser of earlier versions are gone. Choose the AIS boats with the **AIS** tick on the AIS form or on the Leaderboard tab (see [5.7 The Leaderboard Tab](0500-using-agl.md#57-the-leaderboard-tab)).

### 5.4.7 Boat Data Table Button <img src="../img/icons/boat-data-table.png" alt="" class="inline-icon" height="24">

Opens the Boat Data Table shown below based on the AIS selected boats. Each of the columns is sortable by clicking on the column name. This is the same information that is used to create the AIS data feed. The top table is the standard data. The bottom table is the differences from the selected boat.

The table will now show the boat polar being used for that boat. The polar must exist in the polar library, and the polar library must have been set.

<img src="../img/screens/main.boat-data-table.png" alt="" width="900">

### 5.4.8 Boat Horn Radio Button

When checked, the boat horn will sound if

1.  The race has started

2.  The boat has not finished the race

3.  The boat has left the start, and

4.  The boat is twa 0.

### 5.4.9 qtVlm <img src="../img/icons/qtVlm.png" alt="" class="inline-icon" height="24">

If you are a SOL member, and **qtVlm integration** is enabled on the Parameters tab, you will see two additional icons on the toolbar.

Launches qtVlm. This will perform the checks it needs and configure qtVLM as follows:

- Checks that the SOL map tiles and the race's links are in place, and that the qtVlm install is still the version the race was linked to. If not, it asks before it downloads or links anything

- Sets the grib to current_grib.grb

- Sets the polar to the current race polar

- Sets the boat name to match your user name

- Sets the maps to the matching resolution

- Turns the NMEA RMB messages on

- Sets the qtVlm NMEA port to match the AGL one (if different). If qtVlm is already connected on that port, it is left alone and no second qtVlm is started

<img src="../img/icons/qtVlmHide.png" alt="" class="inline-icon" height="18"> <img src="../img/icons/qtVlmShow.png" alt="" class="inline-icon" height="18"> Minimises or maximises qtVlm, depending on the qtVlm current iconified state. This allows the user to pop the qtVlm session linked to this race, and not try to find it on the taskbar.

qtVlm's **Routing**, **Converting Routing to Route**, **Simplification result** and **Optimization results** windows can open behind other windows. The AGL Hub brings them to the front for you, one at a time, and shows a light orange frame round the AGL windows while one is open without the focus. This is described in [2.3.3.6 Managing qtVlm Dialogs](0200-installing-agl.md#2336-managing-qtvlm-dialogs) and is switched on and off with **Manage qtVlm dialogs?** on the hub's Launcher tab.

**Note:** On Linux, if this icon set is not on the toolbar, it means that there is no X11 support installed. To check if you have a real X11 session, enter

```
echo $XDG_SESSION_TYPE; command -v xdotool || echo "xdotool not installed"
```

If **xdotool not installed** is returned, you do not have X11. Install by entering the following in a Terminal window

```
sudo apt install xdotool
```

## 5.5 Routes and Waypoints

A **route** is a named list of waypoints. A **waypoint** that is in no route is a free waypoint. AGL keeps the routes and waypoints of every race in the hub's database, in a folder next to the install folder (`agl_db`, with `agl_db_Beta` and `agl_db_Test` for the beta and test installs). It no longer reads or writes waypoint files. You put routes in with **Import**, and get them out with **Export GPX**.

One route at a time is the **active route**. The edits you make in the graphics, and the commands that use waypoints, work on the active route. Edits are kept at once, so there is no Save.

### 5.5.1 The Routes and Waypoints Form

The **Routes** menu on the AGL window and the **Routes** button on the graphics toolbar open the same form. It stays open while you work, remembers its position and size for each race, and updates itself after every change.

<img src="../img/screens/gui.routes.png" alt="" width="700">

The form lists only what belongs to the race area: the routes whose waypoints are all inside it, and the waypoints inside it. The race's own course marks are listed too, but they are read only.

**Routes list**

- **Active:** the route the commands use. Only one route can be ticked.
- **Show:** tick it to draw the route on the graphics. Waypoints start hidden; the waypoints of a shown route are drawn with the route anyway. The active route is drawn blue, and each other shown route takes the next free colour. The **Colour** box shows it.
- **Name:** click to rename the route. Route names must be different from each other and cannot contain `!`.
- The waypoints a route has passed are ticked **Passed**, and the segments leading to them are grey. **Clear Passed** unticks them.

**Waypoints list.** Select a route to see its waypoints. The **ID** column after the name is the number that identifies the waypoint: waypoint names no longer have to be different, so two waypoints can have the same name. The graphics labels, the edit forms and the hub show the real name. You can change the name of a waypoint of your own, and its Lat and Lon (inside the race area only). **In routes** says how many routes use a waypoint. A waypoint of a route shows its command, for example `WP10 (+P)`.

**Buttons:**

- **Import** reads a GPX file into a route (an older .wpt file can also be imported). A waypoint with the same name at the same place is reused; otherwise a new waypoint is made with that name, so a name already in use is accepted and AGL does not ask. A route that crosses the edge of the race area is not imported, but the waypoints of it that are inside are added as free waypoints.

  <img src="../img/screens/dlg.routes-an-imported-route-crosses-the-race-area.png" alt="" width="500">

- **Export GPX** saves the selected route as a GPX file.
- **New route** asks for a name, makes an empty route and makes it the active route. Put waypoints in it with **Insert**, **New** and **Add** on the graphics.
- **Copy route** makes a copy of the selected route together with a copy of each of its waypoints. Every waypoint of the copy is a new waypoint, and it keeps its name unless a waypoint prefix or suffix is given on the form, which is then added to the name. A prefix or suffix is not needed. If the route name is not changed, the prefix and suffix are added to it too, and a number when the name is taken.

  <img src="../img/screens/gui.copy-route.png" alt="" width="500">

- **Delete route** deletes the selected routes, after one question.
- **Delete waypoint** deletes every selected waypoint, after one question that lists them (up to 15 names, then a count). Course waypoints in the selection are skipped, and the question says so. A waypoint that a route still uses is not deleted: one message after the others lists those waypoints and why.
- **Copy waypoint** works on the selected waypoints.
- **Refresh** reads the lists again. It is rarely needed.

When you open a race that has routes from earlier years, the form can move them to this race (**Yes**, **No**, **Always** or **Never**).

The divider between the upper part (routes) and the lower part (waypoints) of each tab can be dragged. Neither part can be made smaller than about three rows, and the position is kept for the race (the Routes tab and the Deleted tab separately).

Every file chooser AGL opens (import a route, export GPX, the race folder chooser and the others) opens at the size it was last closed at. Drag it bigger once and it stays bigger. One size is shared by all of them, and is kept in `hub.properties` as `chooserSize=width,height`. Delete that line to go back to the default.

#### 5.5.1.1 The Deleted Tab

Nothing you delete is lost at once. The **Deleted** tab lists the routes and waypoints you have deleted.

<img src="../img/screens/gui.routes-deleted.png" alt="" width="700">

- Tick **Select** for the routes or waypoints you want. For a route, **Waypoints** also brings back its deleted waypoints.
- **Restore** puts them back.
- **Delete...** deletes them for good, after asking. The question gives the true number. When routes are deleted without their **Waypoints** tick, it also says how many of their waypoints will be disconnected and have to be deleted by hand (waypoints that no other route uses and that the delete does not remove).
- **Merge duplicates** merges duplicate entries.
- **Select All** and **Clear All** are in the right click menu of the lists.

The question when some waypoints would be left without a route:

<img src="../img/screens/dlg.routes-delete-for-good-waypoints-left-over-deleted-tab.png" alt="" width="450">

#### 5.5.1.2 Changing the Waypoints of a Route

Under the table of **Waypoints of the route** (select a route to see it) there are five buttons. The same items are on the right-click menu of the table.

- **Edit...** opens the Waypoint Editor for the selected waypoint. A double-click on a row does the same. You can change the name and position of a waypoint of your own (a course waypoint shows the control and start time only), and the control and start time. **OK** applies the change and **Cancel** drops it.
- **Add** puts the waypoints you selected in the list **Waypoints in the race area** into the route, after the selected row (at the end when no row is selected). Each is a row of its own with no control, and the same waypoint can be added more than once.
- **Remove** takes the selected rows out of the route, after a question. The waypoints stay in the race area.
- **Up** and **Down** move the selected rows, several together, one place.

Each change is saved at once. The **Passed** tick stays with its row when it is moved.

The name and position belong to the waypoint, so a rename or a move changes the waypoint in every route that uses it. The control and the start time belong to this row of this route only.

#### 5.5.1.3 The Course Route

When a race starts, AGL makes a route called Course_&lt;race id&gt; from the marks of the course. Where a mark on land must be rounded, the waypoint also gets the side to leave it on (a control of CP&lt;~ for port or CP&gt;~ for starboard). Marks you pass are marked **Passed**. Where the start and the finish are the same waypoint, passing the start marks only the start as passed, and the finish is passed at the finish. The start mark shows as passed only once the boat itself has started, and after a new registration every mark of the course route shows as not passed again. A Course route that already exists keeps its controls until it is deleted and made again.


### 5.5.2 The Active Route

There are three ways to choose the active route:

- Tick **Active** on the Routes and Waypoints form.
- Use the <img src="../img/icons/folder-yellow_open.png" alt="" class="inline-icon" height="18"> button on the graphics toolbar. It drops a list of the routes, with the active one ticked.
- Choose **Set Active** on the right click menu, then click a drawn route line or one of its waypoints.

The old active route stays shown when another becomes active, so you can switch between two routes quickly with **Set Active**. Hide a route with its **Show** tick, or take it off with **Clear** (Clear never hides the active route). A **Set Active** also clears the undo list, because Undo belongs to the route that was being edited.

The active route is the route that **Verify Course** <img src="../img/icons/waypoint-icon-ok-v.png" alt="" class="inline-icon" height="18"> and **Waypoint To DC** <img src="../img/icons/convert-vmg-waypoint-to-dc.png" alt="" class="inline-icon" height="18"> work on. The route box those commands read follows the active route by itself, so there is nothing to choose in a box.

<img src="../img/screens/gfx.two-routes.png" alt="" width="600">

*Two routes shown: the active route is blue.*

### 5.5.3 Editing Waypoints on the Graphics

The waypoint items of the right click menu work on the active route. Follow the prompts in the top right corner of the graphics, and right click ends or cancels. **Make sure waypoint editing mode is active.** The <img src="../img/icons/edit-dc.png" alt="" class="inline-icon" height="18"> icon must not be selected (grey borders). If it is, click the icon to deselect DC editing. Every segment of the active route is drawn while you pick, blue, and grey where the segment leads to a passed waypoint.

- **Set Active:** click a route line or one of its waypoints to make that route the active one.
- <img src="../img/icons/add-wp.png" alt="" class="inline-icon" height="18"> **New:** puts a free waypoint where you click. It is shown as a black square and is named in the waypoint editor window (a prefix and an increment). Click again for the next one.
- <img src="../img/icons/Insert_Vertex.png" alt="" class="inline-icon" height="18"> **Insert:** puts a new waypoint where you click into the segment of the active route that you pick. Near the start of the route it goes in front, otherwise it goes on the end. The waypoint editor pops up.
- <img src="../img/icons/increase.png" alt="" class="inline-icon" height="18"> **Add:** the first click picks the segment, or the end of the active route. Then click existing drawn waypoints (free waypoints, waypoints of other shown routes, course marks) and they go in, in the order you click, with the control set in the waypoint editor. After the first click a line shows which two waypoints the next one goes between. A waypoint already in the route is refused.
- <img src="../img/icons/move_wp.png" alt="" class="inline-icon" height="18"> **Move:** moves a waypoint.
- <img src="../img/icons/edit-5.png" alt="" class="inline-icon" height="18"> **Edit:** edits a waypoint. The Waypoint Values form pops up, with the name, the position, and the control type and waypoint date. The date is shown even when it has already passed.

  <img src="../img/screens/gfx.waypoint-values.png" alt="" width="400">

- <img src="../img/icons/go-next-red.png" alt="" class="inline-icon" height="18"> **Remove:** takes the waypoint out of the active route. It stays as a free waypoint, and stays shown.
- <img src="../img/icons/delete.png" alt="" class="inline-icon" height="18"> **Delete:** takes the waypoint out of the route and deletes it. It can be brought back with **Restore** on the Deleted tab. A free waypoint can be deleted too: click it, then click again to confirm. A course mark, or a waypoint another route still uses, is only removed.
- <img src="../img/icons/Follow.png" alt="" class="inline-icon" height="18"> **Follow:** see [5.5.4 Follow](0500-using-agl.md#554-follow).

Move, Insert, New and Add refuse a position outside the race area, and the waypoint stays picked up for Move. The course marks of the race cannot be edited. If there is no active route, the edits are not kept and the Feedback says so.

**Waypoints at the same spot.** When Edit, Add, Remove or Delete is clicked where more than one waypoint is drawn (within about 6 pixels of the nearest), a small dialog opens at the mouse with a check box for each: a waypoint of the route being edited (with its place in the route and its control), a free waypoint, a waypoint of another shown route, or a course mark. The nearest is ticked. Edit and Add take one waypoint (ticking another clears the first). Remove and Delete take every ticked waypoint, so duplicates can be taken out together, and the usual confirming click follows. Cancel, or no tick, does nothing. When only one waypoint is there nothing is asked.

<img src="../img/screens/dlg.waypoints-at-the-same-spot-edit-or-add-tick-one.png" alt="" width="600">

<img src="../img/screens/dlg.waypoints-at-the-same-spot-remove-or-delete-tick-several.png" alt="" width="700">

While you edit waypoints, the keys **D** (delete), **E** (edit), **I** (insert) and **M** (move) also work.

### 5.5.4 Follow

Follow inserts waypoints that go round the coast between two waypoints, so that a route that crosses an island or headland is taken round it. It is for waypoints only, not DCs, and it is available to SOL members. You need at least two waypoints.

1. Choose **Follow** from the right click menu. The prompt at the top right says **Select segment to insert ( right click cancel)**.

2. Click the line between the two waypoints that crosses the land. Inactive waypoints (those with a ! at the start of the name) are skipped: the segment is between the two active waypoints either side of your click. The waypoint editor pops up, as it does for **Insert**. The new waypoints take the name and command of the first waypoint of the segment, so change the control type there if you want something else.

   <img src="../img/manual/image138.png" alt="" width="900">

3. The prompt now says **Click the side of the segment to pass on ( right click cancel)**, and a thin line follows the mouse from the segment. Click on the side of the segment that you want to pass the first island on. That side applies to the first island only. If there are more islands on the segment, each takes whichever side gives the shortest route.

   <img src="../img/manual/image139.png" alt="" width="900">

4. AGL finds the coast that the segment crosses and inserts a waypoint at each corner of the coast that the route must go round (the convex hull), between where the segment first enters the coast and where it last leaves it. The Feedback area says how many waypoints were inserted. If there is nothing to insert, it says why, for example **The segment does not enter and leave any coastline**, and you can click another segment.

   <img src="../img/manual/image140.png" alt="" width="900">

5. Right click cancels at either step. **Undo** and **Redo** on the menu and toolbar take the new waypoints out and put them back.

Two values on the **Parameters** tab, in the **Waypoints** box, set where the waypoints go. **Follow: offset from coast (m)** (10 to start with) moves each point that many metres out from the shore. **Follow: offset along track (m)** (0 to start with) then moves each point along the direction of travel. AGL then checks once more, and adds a point wherever the moved route would still cross the coast.

### 5.5.5 MaxVMG Waypoints <img src="../img/icons/maxVMG.png" alt="" class="inline-icon" height="24">

This section describes how to use the maxVMG waypoints and associated tools. The maxVMG waypoints are driven by a waypoint command stored with the waypoint. The command is made up of up to three characters, e.g. 1P+. The applicable commands are described below.

#### 5.5.5.1 Waypoint Commands

First letter controls for two letter commands are as follows

| **Command** | **Behaviour**                                                                                                                  |
|-------------|--------------------------------------------------------------------------------------------------------------------------------|
| **T**       | Drive twa                                                                                                                      |
| **C**       | Drive CC                                                                                                                       |
| **+**       | Drive maxVMG, starboard first and then tack/gybe on port. Honours the waypoint.                                                |
| **-**       | Drive maxVMG, port first and then tack/gybe on starboard. Honours the waypoint.                                                |
| **1**       | Drive maxVMG only, based on current boat TWA until the closest point to the waypoint is reached. Does not honour the waypoint. |
| **2**       | Drive direct and then maxVMG if required. Does not honour the waypoint.                                                        |
| **3**       | Drive maxVMG only qtVlm style. Will tack/gybe as necessary to reach the waypoint. Does not honour the waypoint.                |

The second letter controls performance loss, either P or N. e.g. CP will drive CC and apply performance loss when driving **TO** that waypoint. CN will drive CC and not apply PL when driving **TO** that waypoint.

**Caution:** Performance loss behaviour at the **current waypoint** that is **being rounded** is determined by the setting on the **waypoint being driven to**.

There are three commands which use three letters. Their behaviour is documented below

| **1<sup>st</sup>** | **2<sup>nd</sup>** | **3<sup>rd</sup>** | **Behaviour**                                                                                    |
|--------------------|--------------------|--------------------|--------------------------------------------------------------------------------------------------|
| **1, 2 or 3**      | **P or N**         | **+**              | Same behaviour as above, but starts out on starboard. Does not honour the waypoint. e.g. **2P+** |
| **1, 2 or 3**      | **P or N**         | **-**              | Same behaviour as above, but starts out on port. Does not honour the waypoint. e.g. **3P-**      |

Some examples of these waypoint types

**-P**

<img src="../img/manual/image146.png" alt="" width="447">

**+P (with waypoint date)**

<img src="../img/manual/image147.png" alt="" width="435">

**1P- (with waypoint date)**

<img src="../img/manual/image148.png" alt="" width="470">

**3P+ (with waypoint date)**

<img src="../img/manual/image149.png" alt="" width="457">

If the boat has already sailed the pivot of a **+P**, **-P**, **FP+** or **FP-** waypoint (for example after a DC regeneration), AGL goes direct to the mark if it can. If not, it sails one maxVMG leg on the tack the boat is on, and if that cannot reach the mark it makes the route for the opposite sign.

#### 5.5.5.2 Editing a Waypoint <img src="../img/icons/edit-5.png" alt="" class="inline-icon" height="24">

To change the waypoint name or command, use the Edit option and follow the prompts in the top right corner.

**Caution:** Make sure waypoint editing mode is active. This <img src="../img/icons/edit-dc.png" alt="" class="inline-icon" height="18"> icon must not be selected (grey borders). If it is, click the icon to deselect DC editing.

The maxVMG waypoint also supports a waypoint-based start time. A waypoint start can be delayed until a specific time and any existing DCs will be used to fill in the time from when the previous waypoint was reached until the time specified. The format is the same as before, and the date picker can be used.

<img src="../img/manual/image150.png" alt="" width="211">

### 5.5.6 Using Waypoint To DC <img src="../img/icons/convert-vmg-waypoint-to-dc.png" alt="" class="inline-icon" height="24">

After checking that the waypoints produce the desired result, the <img src="../img/icons/convert-vmg-waypoint-to-dc.png" alt="" class="inline-icon" height="18"> can be used. The command generates a set of DCs that match the waypoint path. 

**Note:** If the boat is not moving, the DCs will be a snapshot at that time, and the DCs will move as time moves on. The only time that they are valid with a stopped boat is during the haulback, and the boat is stopped.

### 5.5.7 Waypoints and Routes in the Hub

The hub has a **Routes > Waypoints and Routes...** window that shows the routes and waypoints of every race, with a **Race** column, an **ID** column after each waypoint name and no race area filter. Use it to clear out the routes and waypoints of old races. There is no import in this window.

<img src="../img/screens/hub.hub-waypoints-routes.png" alt="" width="700">

- Tick the routes or waypoints and press **Delete**. A waypoint that a route uses is refused, and the route names are given.
- The **Deleted** tab has **Restore** and **Delete...** (for good, after asking). **Select All** and **Clear All** are in the right click menu of the lists.

<img src="../img/screens/hub.hub-waypoints-routes-deleted.png" alt="" width="700">

## 5.6 Import File Formats

### 5.6.1 GPX File

The import supports gpx files that have been exported in the route format. The file must be similar to the below.

*&lt;?xml version="1.0" encoding="UTF-8"?&gt;*

***&lt;gpx** version="1.1" **creator="Expedition** - https://www.ExpeditionMarine.com" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:exp="https://www.expeditionmarine.com/xmlschemas" xsi:schemaLocation="http://www.topografix.com/GPX/1/1 http://www.topografix.com/GPX/1/1/gpx.xsd https://www.expeditionmarine.com/xmlschemas https://www.expeditionmarine.com/xmlschemas/GpxExtensions.xsd" xmlns="http://www.topografix.com/GPX/1/1"&gt;*

***&lt;rte&gt;***

***&lt;rtept lat="-35.968317" lon="27.760750"&gt;***

***&lt;time&gt;**2025-06-17T10:07:40Z&lt;/time&gt;*

*&lt;/rtept&gt;*

*&lt;rtept lat="-35.922217" lon="27.844973"&gt;*

*&lt;time&gt;2025-06-17T10:32:20Z&lt;/time&gt;*

*&lt;/rtept&gt;*

*&lt;/rte&gt;*

*&lt;/gpx&gt;*

It must contain the tags of **&lt;gpx, &lt;rte&gt;, &lt;rtept lat =”….” lon =”…”&gt;** and **&lt;time&gt;**. Other tags may and will exist, but they are ignored. For example, the full Expedition **&lt;rtept&gt;** tag contains the following. Only the lat, lon and time are used. The rest are ignored.

*&lt;rtept **lat="-35.968317" lon="27.760750"**&gt;*

*&lt;name&gt;Opt0&lt;/name&gt;*

***&lt;time&gt;2025-06-17T10:07:40Z&lt;/time&gt;***

*&lt;extensions&gt;*

*&lt;exp:twd&gt;280&lt;/exp:twd&gt;*

*&lt;exp:tws&gt;20.2&lt;/exp:tws&gt;*

*&lt;exp:twa&gt;-136&lt;/exp:twa&gt;*

*&lt;exp:targtwa&gt;172&lt;/exp:targtwa&gt;*

*&lt;exp:bsp&gt;12.0&lt;/exp:bsp&gt;*

*&lt;exp:brg&gt;056&lt;/exp:brg&gt;*

*&lt;exp:rng&gt;4.95&lt;/exp:rng&gt;*

*&lt;exp:awa&gt;-101&lt;/exp:awa&gt;*

*&lt;exp:aws&gt;14.2&lt;/exp:aws&gt;*

*&lt;exp:motor&gt;false&lt;/exp:motor&gt;*

*&lt;exp:mslp&gt;1017.31&lt;/exp:mslp&gt;*

*&lt;/extensions&gt;*

*&lt;/rtept&gt;*

The **&lt;gpx** tag must contain the attribute **creator=”….”** It must also have the word **Expedition** or **qtVlm** somewhere in the value.

### 5.6.2 CSV File

**Important**: Whilst the CSV file works, it does require a valid data format to be entered and produces a less precise route to the **Route>Export** in qtVlm. This method is not recommended.

The importer has been written to suit qtVlm csv file formats, but may suit other file formats. For the importer to work, it must have a header row with column names as defined below.

**Date; TWS ; TWD ; TWA ; SOG ; COG (T) ; AWS ; AWA ; LON BOAT ; LAT BOAT ;**

The column and data separator is set as “**;”** and no other separator will work. The file may have additional columns and the column order does not matter. **COG** may be defined as **COG** or **COG(T)** only. No other variants will work. Column names are not case-sensitive.

**Note:** The sign on **TWA** in the input file is ignored and is determined from **AWA** where a negative AWA has a positive TWA and vice versa.

Provided the file format matches these requirements, the loader should work.

#### 5.6.2.1 Date Format

The **Parameters** tab has a field called **DC import date format.** This is used to specify the date format of the DC import file. From qtVlm, csv route export, these will typically be either dd/MM/yyyy HH:mm or MM/dd/yyyy HH:mm. Other formats can be defined as per [SimpleDateFormat (Java SE 25 & JDK 25) (oracle.com)](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/text/SimpleDateFormat.html).


## 5.7 The Leaderboard Tab

The **Leaderboard** tab sits before the **Chats** tab. It cannot be chosen until the first complete boat list has arrived from the server.
<img src="../img/screens/main.leaderboard.png" alt="" width="900">

The toolbar has a **Show Graphics** button <img src="../img/icons/applications-internet.png" alt="" class="inline-icon" height="18"> (it shows the graphics, as on the Control tab), a **Filter** box, a **Columns** button and an **SOL leaderboard** button. The table lists every boat of the race (not only the AIS boats) with a flag, an **AIS** tick and the fields of the Boat Data Table: Name, Polar, Posn, DBL, SOG, COG, TWS, TWA, TWD, VMG, VMC, Target, DTT, DTG, LAT and LON.

- Click a column heading to sort by it.
- **Filter** shows only the boats whose name contains the text you type, in upper or lower case, as you type.
- **Columns** chooses the columns shown. The choice is not kept when AGL is closed.
- The **AIS** tick adds a boat to the AIS list or takes it off. Your own boat is always an AIS boat and its tick cannot be changed. It is the same list as on the AIS form (see [5.3.4 The AIS Form](0500-using-agl.md#534-the-ais-form)). The list is kept in the race's ini file and is applied when AGL starts.
- **SOL leaderboard** opens the race's leaderboard page on the SailOnline website (on the beta server, beta.sailonline.org, for a beta race). If the browser cannot be opened, AGL shows the address.
- Double-click a boat row (not the AIS tick), or right-click and choose **Centre**, to put that boat in the middle of the graphics and pin its tooltip. If the graphics are not open they are opened first. A boat that is not shown is turned on first: AIS boats are switched on, and **Show other boats** too if it is not an AIS boat.
- Hovering on a flag will show the country as a tooltip.
