Use the sniper.ps1 to calculate how much it would take to lock in a position. It does not calculate whether it is a good deal or not.

usage:   powershell .\sniper.ps1 -currentTotalInvestment 9817 -totalInvestmentToFlip 21777 -investorAmountToBeat 961<BR/>
         powershell .\sniper.ps1 -total 9817 -max 21777 -beat 961<BR/>
         powershell .\sniper.ps1 -c 9817 -m 21777 -b 961<BR/>
<BR/>
(numbers based on the below screenshot)
![image](https://user-images.githubusercontent.com/129926630/232962808-134c282d-1cac-411a-8171-5a17d9847e77.png)


output:
6461
<BR/>
<BR/>
It would take 6461 FP to lock in slot 1 in the above example, but a 1.9 return is only 4950 so this would not be a good GB to snipe at this time.