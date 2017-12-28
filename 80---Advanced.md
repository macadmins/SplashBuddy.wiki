# Advanced

## SoftwareArray

When SplashBuddy launches, `/Library/Preferences/io.fti.SplasbBuddy.plist` is read and the Software items are built in SoftwareArray and tagged as `displayToUser`.

                                                      
                                                      
                                ┌────────────────────┐
                                │                    │
                                │ /var/log/jamf.log  │
                                │                    │
                                │                    │
                                └────────────────────┘
                                           │          
                                           │          
                                      Continuous      
                                           │          
                                           ▼          
                                ┌────────────────────┐
                                │                    │
                                │   SoftwareArray    │
                                │                    │
                                │                    │
                                └────────────────────┘
                                           ▲          
                                           │          
                                           │          
                                           │          
                                       At start       
                                           │          
                                           │          
                                ┌────────────────────┐
                                │                    │
                                │/L/P/io.fti.SplashBu│
                                │     ddy.plist      │
                                │                    │
                                └────────────────────┘

Then SplashBuddy starts parsing `/var/log/jamf.log` and either updates or creates the Software items in SoftwareArray.

SoftwareArray is continuously evaluated and the following notifications are set:

- CanContinue
- DoneInstalling
- AllSuccess
- ErrorWhileInstalling
- Processing

![](images/SB_SoftwareArray.png)

These notifications are caught by the GUI and actions are performed:

![](images/SB_SoftwareArray_Actions.png)