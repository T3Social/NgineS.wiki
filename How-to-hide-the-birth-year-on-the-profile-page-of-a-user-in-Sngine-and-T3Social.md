## Problem: The Birth year shows up on profile page and can't be hidden
https://.../settings/profile - there seems to be no way to hide ONLY the Birth year but keeping the birth day and month visible. 
(That is possible on many other social media). 
So people can gratulate each other at the day but don't know the real age. Many don't like that the birth-year shows up.

### Solution 1: Hiding the birthdate for all users always on the profile page.
by Sihandra: https://github.com/T3Social/Sngine-Community-Edition/issues/19

I edited Profile.tpl and took out the %Y here: date_format:"%d/%m"}. Now it only shows the date as 01/15 with no year.

before start - with full birth date - line: 528
```
                                    {if $profile['user_birthdate'] != null}
                                        {if $profile['user_id'] == $user->_data['user_id'] || $profile['user_privacy_birthdate'] == "public" || ($profile['user_privacy_birthdate'] == "friends" && $profile['we_friends'])}
                                            <li>
                                                <div class="about-list-item">
                                                    <i class="fa fa-birthday-cake fa-fw fa-lg"></i>
                                                    {if $system['system_datetime_format'] == "d/m/Y H:i"}
                                                        {$profile['user_birthdate']|date_format:"%d/%m/%Y"}
                                                    {else}
                                                        {$profile['user_birthdate']|date_format:"%m/%d/%Y"}
                                                    {/if}
                                                    
                                                </div>
                                            </li>
                                        {/if}
                                    {/if}
```
![Showing birthyear in profile 1 tpl](https://user-images.githubusercontent.com/1982011/109265430-1ecaac80-7839-11eb-86e6-0f7de5391ddb.png)

after - deleting the birth-year - %Y - start line: 528

```
                                    {if $profile['user_birthdate'] != null}
                                        {if $profile['user_id'] == $user->_data['user_id'] || $profile['user_privacy_birthdate'] == "public" || ($profile['user_privacy_birthdate'] == "friends" && $profile['we_friends'])}
                                            <li>
                                                <div class="about-list-item">
                                                    <i class="fa fa-birthday-cake fa-fw fa-lg"></i>
                                                    {if $system['system_datetime_format'] == "d/m/Y H:i"}
                                                        {$profile['user_birthdate']|date_format:"%d/%m"}
                                                    {else}
                                                        {$profile['user_birthdate']|date_format:"%m/%d"}
                                                    {/if}
                                                    
                                                </div>
                                            </li>
                                        {/if}
                                    {/if}
```
![Hiding birthyear in profile 1 tpl](https://user-images.githubusercontent.com/1982011/109265423-1c685280-7839-11eb-8584-735ca00e1f38.png)



### Solution 2: The user can choose if he like to show or hide his birth-year on his profile page

Coming soon: What has to be changed to enable the user to choose if he would like to show the birthdate or not show the birthdate?

## Issue:
https://github.com/T3Social/T3Social-Community/issues/19