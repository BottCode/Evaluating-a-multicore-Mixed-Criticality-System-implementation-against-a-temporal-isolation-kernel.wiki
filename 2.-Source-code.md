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

# `CPU_BE_Detected` procedure
```Ada
procedure CPU_BE_Detected (E : in out Timing_Event) is
  CPU_Id : constant CPU := Current_CPU;
  Self_Id : constant Thread_Id := Running_Thread;
  Cancelled : Boolean;
begin
  -- Disable interrupts
  System.BB.Protection.Enter_Kernel;

  if Get_Core_Mode (CPU_Id) = LOW then
     if Self_Id.Criticality_Level = HIGH then
        Clear_Monitor (Cancelled);

        Set_Core_Mode (HIGH, CPU_Id);
        Enter_In_HI_Crit_Mode;

        Start_Monitor (Self_Id.Active_Budget);
     else
        -- Invalid execution: a LO-crit task
        -- has exceeded its LO-crit budget.
        Stop_Execution;
     end if;
  else -- Get_Core_Mode (CPU_Id) is HIGH
    -- Invalid execution: a task has exceeded its 
    -- criticality-level budget during HI-crit mode.
    Stop_Execution;
  end if;
    
  -- Enable interrupts
  System.BB.Protection.Leave_Kernel;
end CPU_BE_Detected;
```

# `Start_Monitor` procedure
```Ada
procedure Start_Monitor (For_Time : System.BB.Time.Time_Span) is
  --  stack allocation
begin
  --  ... log stuff ...

  Set_Handler
        (Event =>
            BE_Happened (CPU_Id),
        At_Time =>
            For_Time + Real_Time_No_Elab.Clock,
        Handler =>
            CPU_BE_Detected'Access);
end Start_Monitor;
```

# `Clear_Monitor` procedure
```Ada
procedure Clear_Monitor (Cancelled : out Boolean) is
  Self_Id : constant Thread_Id := Running_Thread;
  CPU_Id  : constant System.Multiprocessors.CPU := Self_Id.Current_CPU;
begin
  -- Clear the Timing_Event
  Cancel_Handler (BE_Happened (CPU_Id), Cancelled);

  -- Update the left budget
  if Self_Id.State = Runnable then
     Self_Id.Current_Budget :=
       Self_Id.Current_Budget - 
       Self_Id.Time_Just_Spent_On_CPU;
  end if;
end Clear_Monitor;
```

# Synthetic task

Check the `Small_Whetstone` procedure [here](https://github.com/BottCode/synthetic-Ada-tasksets-generation-for-a-MCS-semi-partitioned-model-or-RTEMS-on-XtratuM/blob/1ece41d05717d902eb6023e0a7c4fb46cc80ce56/dual-core-version/Ada_tasksets/common/production_workload.adb)

```Ada
task body Synthetic_Task is
    Next_Period : Ada.Real_Time.Time := Ada.Real_Time.Time_First + Ada.Real_Time.Microseconds (Initial_Delay.Delay_Time);
    Period_To_Add : constant Ada.Real_Time.Time_Span := Ada.Real_Time.Microseconds (Period);
    I : Natural := 0;
begin
    --  Initialization operations ...
    loop
        delay until Next_Period;

        --  The following procedure "stresses" the processor, with a lot of arithmetical operations, in a time-controlled way.
        Small_Whetstone (Get_Workload (Task_ID, I));
        I := I + 1;
        Next_Period := Next_Period + Period_To_Add;
    end loop;
end Syntetic_Task;
```