In this page we report the most important pieces of source code.

# `CPU_Budget_Monitor` package
```Ada
with System.Multiprocessors;
with System.BB.Threads;
with System.BB.Time;
with System;

package CPU_Budget_Monitor is
   pragma Preelaborate;
   type CPU_Budget_Exceeded is new Timing_Event with
        record
            Id : System.BB.Threads.Thread_Id; 
        end record;
   BE_Happened : array (System.Multiprocessors.CPU)
                            of CPU_Budget_Exceeded;
   --  A timing event for each CPU.

   --  CPU_Budget_Exceeded handler.
   procedure CPU_BE_Detected (E : in out Timing_Event);
   procedure Start_Monitor (For_Time : System.BB.Time.Time_Span);
   procedure Clear_Monitor (Cancelled : out Boolean);
end CPU_Budget_Monitor;
```