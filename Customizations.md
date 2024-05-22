All currently available customizations and instructions on how to apply them.

* [Custom Crosshairs](https://github.com/TheKins/frankenhud/wiki/Customizations/#custom-crosshairs)
* [Transparent Viewmodels](https://github.com/TheKins/frankenhud/wiki/Customizations/#transparent-viewmodels)
* [Speedometer](https://github.com/TheKins/frankenhud/wiki/Customizations/#speedometer)
* [Alternate TargetID Health Style](https://github.com/TheKins/frankenhud/wiki/Customizations/#alternate-targetid-health-style)
* [Alternate taskbar TF2 icon](https://github.com/TheKins/frankenhud/wiki/Customizations/#alternate-taskbar-tf2-icon)
* [Default Killfeed](https://github.com/TheKins/frankenhud/wiki/Customizations/#default-killfeed)
* [Default Match HUD](https://github.com/TheKins/frankenhud/wiki/Customizations/#default-match-hud)
* [No gib-pointout bubbles on freezecam](https://github.com/TheKins/frankenhud/wiki/Customizations/#no-gib-pointout-bubbles-on-freezecam)
* [No item box on freezecam](https://github.com/TheKins/frankenhud/wiki/Customizations/#no-item-box-on-freezecam)
* [Old Killstreak Counter](https://github.com/TheKins/frankenhud/wiki/Customizations/#old-killstreak-counter)
* [Old Scoreboard](https://github.com/TheKins/frankenhud/wiki/Customizations/#old-scoreboard)
* [Old Main Menu](https://github.com/TheKins/frankenhud/wiki/Customizations/#old-main-menu)
* [TF2-Styled Menus](https://github.com/TheKins/frankenhud/wiki/Customizations/#tf2-styled-menus)
* [TF2-Styled Fonts](https://github.com/TheKins/frankenhud/wiki/Customizations/#tf2-styled-fonts)

## Custom Crosshairs

Enabling:

1. Navigate to **#extras\crosshairs** and open crosshair.res
2. Set "visible" value to 1.
3. To change the crosshair type, choose a crosshair from the screenshot below and change the value for "labelText" to whatever letter or number is attached to the crosshair. For example, with `"labelText" "g"` you will get the TF2 logo crosshair.
4. To enable the hitmarker, open **crosshair_animation.txt** (it's in the same folder) and uncomment the "Animate "CustomCrosshair"" lines (remove the // before them). 
5. To change the colors of the crosshair or the hitmarker, navigate to **resource** and open **clientscheme.res**. Their colors are defined near the top of the file.

![TF2Crosshairs](https://github.com/TheKins/frankenhud/assets/50501742/ecf533f7-98a3-4c24-aa56-36a657a94529)

## Transparent Viewmodels

Enabling: Navigate to **#extras\transparent-viewmodels**, open transparent_viewmodels.res **and uncomment (remove the // before the #base line).** End result should look like this:

![Screenshot 2024-03-13 200721](https://github.com/TheKins/frankenhud/assets/50501742/5a100066-2e70-4800-99e1-3b2e13d334b7)

![607d1c1e034af](https://github.com/TheKins/frankenhud/assets/50501742/270ab2f6-4bf8-4b4e-b5ce-65173c604bf9)

## Speedometer

Enabling: Navigate to **#extras\speedometer**, open speedometer.res **and uncomment (remove the // before the #base line).** End result should look like this:

![Screenshot 2024-03-13 200258](https://github.com/TheKins/frankenhud/assets/50501742/eedcd3a4-52dd-443f-ac25-ee86bbe143b8)

![Screenshot 2024-03-29 145852](https://github.com/TheKins/frankenhud/assets/50501742/5b36f33b-46c5-4ee8-89f6-5ed003419e14)

## Alternate TargetID Health Style

Alternative look of the health value in some panels like targetID, tournament spectator HUD and some others.

Installation: Navigate to **#extras\alternate targetid** and copy-paste all files into frankenhud-master\resource\ui.

![20240313191237_1](https://github.com/TheKins/frankenhud/assets/50501742/1addbb8b-8b9c-4ab9-a404-e3dbbbcb4f13)

## Alternate taskbar TF2 icon

Installation: Navigate to **#extras\alternate win7 taskbar icon** and copy-paste the file into frankenhud-master\resource.

![Screenshot 2024-03-13 193701](https://github.com/TheKins/frankenhud/assets/50501742/4b88b350-ae10-4a5c-b74d-ab0f32e3f004)

## Default Killfeed

Changes the killfeed to its default state.

Enabling: Navigate to **scripts\hudlayout.res**, find **HudDeathNotice** (best to use CTRL+F) and copy-paste this in its place:

```
	HudDeathNotice
	{
		"fieldName" "HudDeathNotice"
		"visible" "1"
		"enabled" "1"
		"xpos"	 "r640"
		"ypos"	 "20"
		"wide"	 "628"
		"tall"	 "468"

		"MaxDeathNotices" "4"
		"IconScale"		"0.35"
		"LineHeight"	  "16"
		"LineSpacing"	  "4"
		"CornerRadius"	  "3"
		"RightJustify"	  "1"	// If 1, draw notices from the right

		"TextFont"		"Default"

		"TeamBlue"		"HUDBlueTeamSolid"
		"TeamRed"		"HUDRedTeamSolid"
		"IconColor"		"HudWhite"
		"LocalPlayerColor"	"HUDBlack"

		"BaseBackgroundColor"	"46 43 42 200"
		"LocalBackgroundColor"	"255 255 255 200"
	}
```

## Default Match HUD

Reverts the match HUD to its default state.

Installation: Navigate to **#extras\default-match-hud** and copy-paste the **hudlayout.res** file into the **scripts** folder.
Additionally, you will need to delete the following files:

* hudmatchstatus.res
* hudobjectivekothtimepanel.res
* hudobjectivestatus.res
* hudobjectivetimepanel.res

## No gib-pointout bubbles on freezecam

Removes panels that show up on freeze cam sometimes that point at your gibs.

Installation: Navigate to **#extras\no gib-pointout bubbles on freezecam** and copy-paste the file into frankenhud-master\resource\ui.

## No item box on freezecam

Removes the item panel from freeze cam.

Installation: Navigate to **#extras\no item box on freezecam** and copy-paste the file into frankenhud-master\resource\ui.

## Old Killstreak Counter

Changes the killstreak counter to an older one.

![305752085-4035e4b2-7d53-49e5-acb7-9b50ccd77212](https://github.com/TheKins/frankenhud/assets/50501742/0f44fa18-266c-4da8-a6e2-9eccb81e297b)

Installation: Navigate to **#extras\old-killstreak** and copy-paste the file into frankenhud-master\resource\ui.

## Old Scoreboard

Changes the scoreboard to an older one. 

Warning: The scoreboard might have some visual issues in matchmaking modes, especially with things like class icons or others as those can't be moved. 

![305752067-d4e2c79b-7773-4d5e-b155-09be07370ec9](https://github.com/TheKins/frankenhud/assets/50501742/0b6a606d-7db1-4761-8334-a84bc25e4b3a)

Installation: Navigate to **#extras\old-scoreboard** and copy-paste the file into frankenhud-master\resource\ui.

## Old Main Menu

Changes the main menu to the pre-rework one.

![20240317185514_1](https://github.com/TheKins/frankenhud/assets/50501742/e06b717a-03b3-4398-9265-dbae80843ac0)

Installation:

1. Navigate to **#extras\old-main-menu** and copy-paste all files into frankenhud-master\resource\ui.
2. Delete the following files: **matchmakingdashboard.res, matchmakingdashboardsidepanel.res and statsummary_embedded.res**.

## TF2-Styled Menus

This makes all VGUI panels/menus (such as options menu, server browser etc.) fit the TF2 style better, also changes the font to a TF2 one. This affects the chat font as well.

Warning: This hasn't been tested on the latest updates and might not work properly. Let us know if there are issues.

Installation: Navigate to **#extras\tf2-style menus** and copy-paste all files into frankenhud-master\resource.

![584cbdc6afa4d](https://github.com/TheKins/frankenhud/assets/50501742/c65491e1-6ec4-4e41-b4cd-7532f818a946)

## TF2-Styled Fonts

Changes the font for all VGUI panels/menus to a TF2 one. Also affects the chat font.

Warning: This customization will definitely cause issues with the HUD due to clientscheme updates. Use at your own risk.

Installation: Navigate to **#extras\tf2-style fonts** and copy-paste all files into frankenhud-master\resource.

![584cbdca3db36](https://github.com/TheKins/frankenhud/assets/50501742/e7ae9199-0c0e-428e-8374-b3337c9c6733)













