# Silver Sound resources

In order to download and keep the resources available here updated you first need to download and install the [ReaPack extension](https://reapack.com/). Follow the instruction on the website and on the Reapack user guide to get general operation instructions.

## Installing this repository

To install this repository in Reapack and be able to search the scripts you need to open:

**Extensions > Reapack > Manage Repositories... > Import...**

copy the following url into the dialogue box that opens:

    https://raw.githubusercontent.com/Claudiohbsantos/SilverSound/master/index.xml

## Automatically updating resources

If you want to automatically download and install any updates to scripts and any other downloaded resources from this repository, you need to run the **ReaPack: Synchronize packages** action on every startup. The easy way to do that is to have the [SWS extension](http://www.sws-extension.org/) installed and go into:

**Extensions > Startup Actions > Set Global Startup Action**

and paste the action ID for the **ReaPack: Synchronize packages** action. That can be found by right-clicking the action in the action list and selecting **Copy selected action command ID**. 

This will run the action whenever you start reaper and keep all your downloaded resources updated.