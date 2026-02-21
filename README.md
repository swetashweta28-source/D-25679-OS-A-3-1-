# D-25679-OS-A-3-#include <stdio.h>

int main()
{
    int n = 5;
    int AT[5] = {0, 1, 2, 3, 4};
    int BT[5] = {5, 7, 6, 2, 4};

    int CT[5], TAT[5], WT[5];
    float APAT = 0, AWT = 0;

    
    CT[0] = AT[0] + 
    for(int i = 1; i < n; i++)
    {
        if(CT[i-1] < AT[i])
            CT[i] = AT[i] + BT[i];
        else
            CT[i] = CT[i-1] + 
    for(int i = 0; i < n; i++)
    {
        TAT[i] = CT[i] - AT[i];
        WT[i] = TAT[i] - BT[i];

        APAT += TAT[i];
        AWT += WT[i];
    }

    APAT /= n;
    AWT /= n;

    
    printf("PID\tAT\tBT\tCT\tTAT\tWT\n");
    for(int i = 0; i < n; i++)
    {
        printf("P%d\t%d\t%d\t%d\t%d\t%d\n",
               i, AT[i], BT[i], CT[i], TAT[i], WT[i]);
    }

    printf("\nAverage Turnaround Time (APAT) = %.2f", APAT);
    printf("\nAverage Waiting Time (AWT) = %.2f", AWT);

    return 0;
}
