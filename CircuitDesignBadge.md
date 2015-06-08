

<h1 dir="ltr" id="docs-internal-guid-ef49b749-e442-46cc-596b-0d3999f3a46a">Curiosity Hacked Circuit Design Badge</h1>

<p dir="ltr">(insert badge here)</p>

<h2 dir="ltr">Guild Throughlines</h2>

<p dir="ltr">1. What kinds of ideas and projects catch my attention and make me excited to explore and learn? What concepts and skills would be valuable to me?</p>

<p dir="ltr">2. What steps do I need to take in order to take charge of my own learning?</p>

<p dir="ltr">3. How can I use the resources available to meet my goals?</p>

<p dir="ltr">4. How can I share what I learn with others?</p>

<p dir="ltr">5. How will mastery of a concept or a skill assist my goals?</p>

<p dir="ltr">Badge Design Process</p>
# <p dir="ltr">Identify goals</p>
# <p dir="ltr">generate ideas</p>
# <p dir="ltr">design</p>
# <p dir="ltr">create</p>
# <p dir="ltr">test</p>
# <p dir="ltr">evaluate</p>
# <p dir="ltr">redesign (and repeat 4-7 as necessary)</p>
# <p dir="ltr">share</p>

<p dir="ltr">(insert picture of badge)</p>

<h2 dir="ltr">Badge Overview</h2> <p dir="ltr">(what is the intention of this badge? Why are we doing this? Why is it important?)</p>

* <p dir="ltr">After earning this badge, young hackers will be able to:</p>
** <p dir="ltr">break down a electronics project into specific components</p>
** <p dir="ltr">procure components</p>
** <p dir="ltr">design a schematic and circuit layout to meet their needs using Eagle</p>
** <p dir="ltr">order a circuit board</p>
** <p dir="ltr">test functionality of an ordered board</p>

<h2 dir="ltr">Badge Objectives</h2> <p dir="ltr">(what info needs to be acquired, retained, and applied for skill/concept mastery?)</p>

# <p dir="ltr">Produce a circuit board that works as desired</p>
# <p dir="ltr">Create at least one library part</p>
# <p dir="ltr">Create the spreadsheet with all the parts needed</p>
# <p dir="ltr">Layout and schematic must be neat and logical</p>
## <p dir="ltr">with a minimum of vias</p>
## <p dir="ltr">without any unterminated wires</p>
## <p dir="ltr">all components must be used</p>
## <p dir="ltr">board space must be kept at a minimum</p>
# <p dir="ltr">Explain why each component was used</p>
# <p dir="ltr">Calculate the cost to produce 10, 100, and 1000 of these circuits</p>
<br />
<h2 dir="ltr">Mentor Resources:</h2> <p dir="ltr">(websites, etc we have found helpful for supporting mentors in guiding this badge)</p>

<br /><br /><br />
<h2 dir="ltr">Lessons and Activities to support Badge Objectives:</h2>

<p dir="ltr">Note: These are activities and resources meant to help facilitate the acquisition and retention of the skill or concept being mastered. They are not, however, mandatory. A dialogue between the Mentor and young hacker should result in a plan to meet the requirements of this badge with the child’s vision as the guide. That may include some or all of the activities below, or it may be designing a new project. The mentor will help to shape the plan so that the child can master the skills through what he or she deems valuable, while still ensuring a comprehensive education in this skill/concept.</p>

<br /><br />
<h2 dir="ltr">Instruction:</h2>
* <p dir="ltr">Use of Eagle, how circuit design works</p>
* <p dir="ltr">Types of circuit boards</p>
* <p dir="ltr">Types of IC packages</p>
* <p dir="ltr">Cover Circuit design cycle:</p>
<p dir="ltr">1) Describe the goal/purpose</p> <p dir="ltr"> Describe in the finest detail possible what your device does. What does it do? How do people use it? How does it react? What do you see? What do you hear? What happens internally to make that work? What is your budget? Target price?</p> <p dir="ltr">For target price, if you have no idea, you can start by thinking how much you would pay for it in the store. Divide by 3 or 4 to get the price that it costs to make it. That is at quantities usually &gt; 10,000.</p> <p dir="ltr">Prices go up a lot when you make smaller quantities. You can approximate this by doubling the price for every 2 orders of magnitude you reduce the quantity: if it cost $10 at quantity 10000, it might cost $20 at quantity 100. This is a super rough estimate - this varies wildly by the type of component.</p> <p dir="ltr">ex) I'm designing a game system. People play games by pressing buttons and moving a joystick. the signals get sent to a microprocessor, which maintains the state of the game, and displays the state, including elements that I have modified with the buttons and joystick actions on a dot matrix display. I load and start games by interfacing directly with the microprocessor through a computer. I want the Bill of Materials (BOM) to be $15 at quantity 100.</p>

<p dir="ltr">2) Identify the components needed and their requirements</p> <p dir="ltr">Identify all the parts needed to make this work. Using a block diagram, sketch out how components will go together. remember that switches must be read, or directly control an output, so control circuitry may be needed. Also, if there is a required characteristic for a component (current requirements, time requirements, etc) you should note them.</p> <p dir="ltr">ex) I will need 4 buttons and a joystick. The buttons have to be at least 1cm square, so I can hit them easily, and the joystick must have 2 axis and have low (.3G resistance). I will need a dot matrix display and something to drive that. I will need a microprocessor that can drive a dot matrix fast enough to not be noticeable by the human eye (30Hz x 20 columns x 5 rows = 3 Khz). I can use an arduino.</p>

<p dir="ltr">3) Identify the circuit components</p>
* <p dir="ltr">Identify specific components that will meet your requirements. You can find these through various sites:</p>
* <p dir="ltr">Jameco.com   - Limited selection, but good deals</p>
* <p dir="ltr">Digikey.com - Massive selection, pretty good parameteric search</p>
* <p dir="ltr">Mouser.com - Massive selection, searching is pretty bad</p>
* <p dir="ltr">AllElectronics.com - very limited selection, but good deals</p>
* <p dir="ltr"> http://www.goldmine-elec-products.com/ - very limited selection, but good deals</p>
* <p dir="ltr">Octopart - useful for getting the best deal on a component. Searches all distributors.</p>
* <p dir="ltr">It may be helpful to start off on Jameco or AllElectronics, since their limited selection helps narrow the possibilities. Digikey and Mouser have the datasheets, though, which is needed for future steps</p>
* <p dir="ltr">Create a spreadsheet to keep track of these components. The spreadsheet should list:</p>
* <p dir="ltr">Part name (you make this up. recommended: resistors are R1, R1, caps are C1, C2, etc.)</p>
* <p dir="ltr">Manufacturer part number</p>
* <p dir="ltr">Distributor</p>
* <p dir="ltr">link to purchase, or distributor’s part number</p>
* <p dir="ltr">cost</p>
* <p dir="ltr">quantity needed</p>
* <p dir="ltr">package type</p>
* <p dir="ltr">(optional) alternate part numbers that could be used</p>
* <p dir="ltr">Look in the datasheet for each part to see if it needs additional components</p>
<p dir="ltr">ex) The buttons I can use are part XXX - they are the right size and they are fairly cheap.</p>

<p dir="ltr">4) layout the circuit schematic (eagle)</p> <p dir="ltr">Actually lay out how the components will connect electrically</p>
* <p dir="ltr">To determine how a component will connect, look in it’s datasheet</p>
* <p dir="ltr">you may not have the exact part in the eagle libraries (you can also include sparkfun and adafruit libs) If so, you will need to create a new library part! See instruction in the eagle manual.</p>
<p dir="ltr">5) layout the board design (eagle)</p> <p dir="ltr">Lay out where the components will be on the physical board.</p> <p dir="ltr">once all the part are connected electrically, you can arrange their physical positions via the layout tool. (see eagle manual)</p> <p dir="ltr">When you are nearing completion:</p>
* <p dir="ltr">check to make sure you do not have any airwires</p>
* <p dir="ltr">Perform a design rule check (DRC) using the specs from your manufacturer</p>
** <p dir="ltr">we use http://oshpark.com/ </p>
* <p dir="ltr">You may add additional text to your board in what is known as the silkscreen layer. YOu have a top and botton layer that you can write on. Remember that writing on the bottom should look backwards!</p>
* <p dir="ltr">Once you pass DRC, you can generate gerber files using the cam processor (additional instructions about using sfe-gerber, or an osh park cam)</p>
* <p dir="ltr">Print out the gerber files for the board at 100% scale, so you can check that your parts line up correctly</p>
<p dir="ltr">   6) Order your board</p> <p dir="ltr">    Zip up your gerbers and place an order with osh park (Mentor can help)</p> <p dir="ltr">    When you receive your board, solder the components on, and check functionality!</p>

<br /><br />
<p dir="ltr">Additional Resources: (any other resources that may be related to the badge skill, but not essential to the objectives)</p>

<br /><br /><br />
<h2 dir="ltr">Share:</h2> <p dir="ltr">How can I share my knowledge with others? Did I document my project through notes and/or photos? Did I find an activity or resource that was particularly interesting or helpful?</p> <p dir="ltr">Mentors will help our Curiosity Hackers finish their badge by sharing the above on our wiki in the appropriate badge section</p>

<p dir="ltr">badge framework developed by Garratt Gallagher, Roboticist at Google</p>



