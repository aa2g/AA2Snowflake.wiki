Snowflake Guide v3
(v2 available at http://pastebin.com/LNGBZL0K)

------------
Requirements
------------
ReiEdit (http://www.hongfire.com/forum/showthread.php/430353?p=3565250#post3565250)

AA2Snowflake (https://github.com/aa2g/AA2Snowflake)

DIY Personality Pack (https://www.mediafire.com/?tznc1c8dyj27j8i) (not a mod)

------------
Introduction
------------

A snowflaked card is a card that has a custom picture and/or contains clothes on the character that can be loaded into the game.

These can range from being just a simple background and clothes swap, to completely autistic with custom-made poses and even a bio if you're that kind of person.

I won't be covering how to make your own poses but I will be covering how to use already ingame ones.

There is a v2 snowflake guide, but I updated it to use AA2Snowflake which removed any need for encrypting/decrypting files.

Parts 1, 2 and 3 of this guide should not be followed as consecutive steps but as mutually exclusive, but it is possible to do them in conjunction and I will write when and how to do it

Preparations:
 
1. Install all mods you plan to use (if you haven't already)

You can use wizzard or the faster alternative AA2Install (https://github.com/aa2g/AA2Install)

2. Make the card

You should also list the mods that you use in the card in the description, but it's optional to list mods which are pretty much a must-have such as HEXAHP/OC/CC

Make sure to make a backup of your card before you start making a snowflake, you don't want to lose all that hard work after a single fuckup.

NOTE: Make sure AA2Edit is closed before you do anything in AA2Snowflake, or you run the risk of breaking your game

-------------------------
Part 1: Custom Background
-------------------------

This is how simple it is now:

1. Launch AA2Snowflake

2. Select the background type your card has

3. Load the new background you want for your card (has to be a BMP and 800x1200 size)

4. Click save

5. Load your character in AA2Edit and save again.

Now your card has a custom background, if you want to restore the background to what it was originally click Restore or Restore All if you changed multiple backgrounds.

If you want to change the picture in the roster ingame, have a look at JG2_CPL (upillu3022 on uppervolta)

-------------------------
Part 2: Assigning clothes
-------------------------

You'll obviously need to put clothes on the card you're snowflaking for this step. Load the card into a game save (it's easier to sort through ReiEdit if it's a new class), and change the clothes your card is wearing and click "single" to save those clothes.

Take note that the clothes under "Uniform" are the clothes that will appear on the card. If you want the clothes on your card to be different, you can do two sets of snowflakes, one that's correct and one that has the changed clothes. Follow section 3.4 on how to merge them together.

NOTE: This only works on characters that are medium size and weight, if you try it with any other options you will get an invisible body and no clothes. You have two options if this is the case:

1. Make the character regular size and weight just for the snowflake, and follow section 3.4 on how to merge snowflaked cards with the correct ones

2. Follow part 3 instead

If you want a custom background, now's a good time to follow part 1. Make sure to ignore step 5 and to not restore backgrounds.

1. Open ReiEdit, load your game save (not the individual card), select the card you just gave clothes to and export it. Make a backup of that just in case.

2. Open AA2Snowflake, select the Clothes tab and select the gender of the card you're snowflaking.
3. Load your newly exported card, and click save.

4. Open AA2Edit, and click new character (based on the gender of your card)

5. Save the card immediately. If you do something else, the clothes will disappear, and you will have to go back to the main menu and try again.

Your card is now snowflaked and has clothes, and now you can restore the changes you made in AA2Snowflake if you wish.

---------------------------
Part 3: Adding custom poses
---------------------------

Some notes:

This is a much more complicated process than both parts 1 and 2 (but this version is much easier than v2 of the guide), so I'll assume you know your way around the program.

This will fuck up your normal poses and fuck up a lot of other stuff, but that's why we have the restore feature.

Your character height determines the camera position on the card, this can be only be changed by using the AA2EditPatcher ( https://mega.co.nz/#!FwwkiY7a!6qRVKyD9yUh6SvN3lC6WZSpGJnNLfuBjlCSB7nxTpjc ), albeit with limited options and even then it may not work / corrupt your exe)

Small characters will have the camera over their heads, and tall/large ones will have it under their waist.

The personality that you pick for your card will determine where the camera is pointing from left to right.
To be able to change this whilst keeping your normal personality intact will be covered in a later step.

As of writing, AA2Snowflake only has support for the base 24 personalities so no append or custom personalities can be done with this guide (check out v2 of the guide)

---------------
3.1: Setting Up

If you wish to preserve clothing data (for the person who downloads this card to be able to have the clothing on the card already set ingame rather than just the card), you need to do a few extra steps

If you don't, skip to step (1.)

If you do but your card has a height/weight other than normal you'll do this step in 3.2, so skip to step (1.)

If you're still reading this and the three questions above don't apply to you, to preserve clothing data just follow Part 2 with your card, and hold on to the card you end up until the very end of the guide.

1. Open AA2Snowflake, go to the Poses tab and in the group where it says "Part 3.1: Move poses to maker", click backup.

DO NOT click move, do not click restore, do not pick up $200, immediately click the backup button. Make a manual backup of jg2e01_00_00.pp in your AA2Edit data folder if you're paranoid.

2. Click move. It's normal for this to take a minute or two, processing 2GB at a rate of 30mb/s is not very fast.

If you ignored the warning and clicked move without making a backup, you've fucked up your editor for normal use outside of snowflaking, and can only fix it by reinstalling. Dumbass.

While that is all happening, take a look at the poses you want your character to have on the snowflake.

The pictures of female poses are located in the DIY Personality Pack you downloaded as a requirement, while the male ones are here:

http://imgur.com/DRnldtJ,8GmtcC4,bXDG1Tk,LDkVmgC,chlbl7J,ZIpAux7,F5bEJci,BKtOwf4,IeiUgEF,pY81ySZ,KuWJCW5#0 (it's a working link)

(Eyebrow settings aren't supported as of writing)

---------------------
3.2: Setting the pose

Once the poses have been moved and picked a pose that you want your card to have, setting that pose is a very easy step:

1. Open AA2Snowflake and go to the poses tab

2. In the "Part 3.2: Select pose" section, enter the number of the pose you picked for the card

3. Click set

If you want to preserve clothing data but your character was not normal height/weight, now's the time to do that.

1. Follow part 2 and hold onto the card that you make until the very end.

Now this pose is set for all personalities in the maker, to prepare you for the next step:

---------------------------------------
3.2.1: Picking your display personality

This part is the easiest, but takes the longest amount of time. 

All you have to do is this:

1. Make a copy of your original card and load it into AA2Edit

2. Select a different personality to the one the card currently has

3. Save it and have a look at the result

4. Repeat steps 2-3 until desired result

If you end up with the same personality you started with, you can just end snowflaking right here:

Follow the steps in part 2 without restoring anything and you're done. You can now restore everything, and restore your poses if you want to stop snowflaking or leave it since it takes a while to move

If you end up with a different personality, keep following the guide:

---------------------------------
3.3: Changing personality symbols

Since the personality of your actual card doesn't match the one that you've chosen, you'll have to patch it to show the one that you want.

1. Open AA2Snowflake and go to the poses tab and have a look at the "Part 3.3: Change displayed personality" section

2. Set the combobox on the left to the personality that your original card has

3. Set the one on the right to the personality of the one you liked the most in step 3.2.1

4. Click set

Now follow part 2 with the card you ended up with in step 3.2.1, and you should have a personality symbol with the one you patched.

---------------------------
3.4: Changing the card face

Your card is now fully snowflaked, except for the fact that it has the wrong personality. This step fixes that, and is the final step.

1. Open AA2Snowflake and go to the Card Replacer tab

2. Click open, and find:

a. If you are not preserving clothing data, select the backup you made right at the start of the guide.

b. If you are preserving clothing data, select the card you produced via part 2 in step 3.1 OR in 3.2 if your character is not standard height/weight

3- Click the "Replace Card Face" button and find the card you made in step 3.3

4- Save

Now you're finally done. Wasn't that easier than using aa2decrypt?