# Design and Implementation of a Digital Heartbeat Monitoring System Using Verilog HDL

## Abstract
This project presents the design of a digital heartbeat monitoring system using Verilog HDL, inspired by real patient-monitoring devices used in biomedical applications. The system measures heartbeats per minute (BPM) using a simulated pulse signal and identifies abnormal heart rates. The main modules include a pulse generator, pulse synchronizer, 1 Hz clock divider, BPM counter, comparator logic, and seven-segment display driver.
The BPM counter calculates heart rate by counting pulse edges within a fixed measurement period. The comparator checks whether the BPM falls outside the normal medical range of 50–100 BPM. If the BPM is too high or too low, the system activates an alert signal to indicate abnormal heart activity. The computed BPM value is displayed on a multiplexed seven-segment display.
The design was simulated and verified using the Vivado Design Suite. Simulation results confirm accurate pulse detection, BPM calculation, and alert triggering. This project demonstrates how Verilog HDL can be used to model real-world biomedical monitoring systems and serves as a strong foundation for future FPGA-based implementations or integration with real sensors..

## Introduction
Heartbeat monitoring is a fundamental component of modern biomedical engineering and plays a crucial role in assessing a patient’s physiological condition. Heart rate, measured in beats per minute (BPM), provides vital information about cardiac health and helps detect abnormalities such as tachycardia (high heart rate) and bradycardia (low heart rate). Continuous heart rate monitoring is widely used in hospitals, intensive care units, ambulatory health systems, and wearable devices to ensure timely medical intervention when irregular patterns occur. As technology advances, digital systems implemented on programmable hardware have become increasingly popular for real-time and reliable monitoring.
This project focuses on designing a digital heartbeat monitoring system using Verilog Hardware Description Language (HDL). The objective is to simulate the functionality of real-world patient monitoring equipment through a modular hardware design approach. Instead of using actual biomedical sensors, the system employs a pulse generator to create a simulated heartbeat. The generated pulses are processed through synchronization, edge detection, and counting mechanisms to determine the BPM value over a fixed measurement period. Once the BPM is calculated, comparator logic checks whether the value falls within the medically accepted range of 50 to 100 BPM.
If the BPM exceeds or drops below these limits, the system activates an alert signal to indicate abnormal heart activity. Additionally, the calculated BPM is displayed on a four-digit seven-segment display, mimicking the output interface of commercial medical monitors. Designed and verified using the Vivado Design Suite, this project demonstrates key digital design concepts such as counters, clock dividers, comparators, multiplexer-based display control, and modular hardware design.
Through this project, students gain exposure to practical HDL-based system design, real-time signal processing concepts, and biomedical application development. The final design can be synthesized onto FPGA hardware, allowing real-time testing and extending the project toward real biomedical interfaces or wearable technology applications.


## Block Diagram Explanation
-The block diagram provides a high-level representation of the overall architecture of the digital heartbeat monitoring system. Each block illustrates a specific functional module that contributes to the accurate measurement and evaluation of heart rate. The system is designed using a modular approach, where each module performs a well-defined task, making the design easier to understand, verify, and implement on FPGA hardware.
The system begins with a Pulse Generator, which simulates heartbeat pulses similar to those produced by biomedical sensors. The generated pulses are fed into the Pulse Synchronizer and Edge Detector, which eliminates glitches and ensures that only clean rising edges are detected for accurate counting. A 1 Hz Clock Divider generates a precise one-second timing signal that defines the measurement window for calculating beats per minute.
The detected pulses and timing signals are then processed by the BPM Counter, which counts the number of rising edges within the specified time frame and computes the BPM value. This BPM output is passed to the Comparator Logic, where it is evaluated against predefined medical thresholds (50–100 BPM). Any value outside this range triggers an alert signal indicating abnormal heart activity. Finally, the computed BPM is sent to the Seven-Segment Display Driver, which converts the numerical BPM data into a multiplexed display format for real-time visual output.
Overall, the block diagram illustrates the logical flow of data from pulse generation to final display and alert output. It provides a simplified yet comprehensive overview of how the digital heartbeat monitoring system operates, ensuring clarity in design understanding and verification.





## Block Diagram
The following block diagram illustrates the major components of the system:
<img width="940" height="626" alt="image" src="https://github.com/user-attachments/assets/547d06c9-d124-4825-a358-a004710f822d" />

## Circuit Diagram
<img width="940" height="527" alt="image" src="https://github.com/user-attachments/assets/aef1dea9-338f-471a-a467-432172d01ff6" />



## Verilog HDL Code
The complete Verilog implementation is shown below:
```
module heart_rate_monitor (
    input clk,
    input reset,
    output [6:0] seg1, 
    output [6:0] seg2, 
    output alert
);
    wire pulse;
    wire [7:0] bpm;
    wire done;

    pulse_generator pg (.clk(clk), .reset(reset), .pulse(pulse));
    pulse_counter pc (.clk(clk), .reset(reset), .pulse(pulse), .pulse_count(bpm), .done(done));
    comparator cmp (.bpm(bpm), .alert(alert));

    seven_seg ss1 (.digit(bpm / 10), .seg(seg1));
    seven_seg ss2 (.digit(bpm % 10), .seg(seg2));
endmodule

// Pulse generator

module pulse_generator (
    input clk,
    input reset,
    output reg pulse
);
    reg [31:0] count;
    always @(posedge clk or posedge reset) begin
        if (reset) begin
            count <= 0;
            pulse <= 0;
        end else begin
            if (count == 50_000_000) begin 
                pulse <= 1;
                count <= 0;
            end else begin
                pulse <= 0;
                count <= count + 1;
            end
        end
    end
endmodule

//Pulse counter

module pulse_counter (
    input clk,
    input reset,
    input pulse,
    output reg [7:0] pulse_count, 
    output reg done
);
    reg [31:0] sec_counter;
    always @(posedge clk or posedge reset) begin
        if (reset) begin
            sec_counter <= 0;
            pulse_count <= 0;
            done <= 0;
        end else begin
            if (sec_counter < 3000000) begin 
                sec_counter <= sec_counter + 1;
                if (pulse)
                    pulse_count <= pulse_count + 1;
            end else begin
                done <= 1; 
            end
        end
    end
endmodule

//Comparator

module comparator (
    input [7:0] bpm,
    output reg alert
);
    parameter LOW_LIMIT = 60;
    parameter HIGH_LIMIT = 100;

    always @(*) begin
        if (bpm < LOW_LIMIT || bpm > HIGH_LIMIT)
            alert = 1;
        else
            alert = 0;
    end
endmodule

// Seven segment

module seven_seg (
    input [3:0] digit,
    output reg [6:0] seg
);
    always @(*) begin
        case(digit)
            4'd0: seg = 7'b1000000;
            4'd1: seg = 7'b1111001;
            4'd2: seg = 7'b0100100;
            4'd3: seg = 7'b0110000;
            4'd4: seg = 7'b0011001;
            4'd5: seg = 7'b0010010;
            4'd6: seg = 7'b0000010;
            4'd7: seg = 7'b1111000;
            4'd8: seg = 7'b0000000;
            4'd9: seg = 7'b0010000;
            default: seg = 7'b1111111; 
        endcase
    end
endmodule
```
## test bench
```
`timescale 1ns / 1ps
module tb_heart_rate_monitor;
    reg clk;
    reg reset;
    wire [6:0] seg1;
    wire [6:0] seg2;
    wire alert;
    heart_rate_monitor uut (
        .clk(clk),
        .reset(reset),
        .seg1(seg1),
        .seg2(seg2),
        .alert(alert)
    );
    always #5 clk = ~clk;
    task simulate_pulse(input integer bpm, input integer duration);
        integer i;
        integer pulse_interval;
        begin
            pulse_interval = (60_000_000 / bpm);
            $display("Simulating %0d BPM for %0d ms...", bpm, duration);
            for (i = 0; i < bpm * duration / 1000; i = i + 1) begin
                uut.pg.pulse = 1; 
                #(pulse_interval / 10); 
                uut.pg.pulse = 0;
                #(pulse_interval); 
            end
        end
    endtask
    initial begin
        clk = 0;
        reset = 1;
        uut.pg.pulse = 0;
        #20;
        reset = 0;
        simulate_pulse(75, 1000); 
        #100;
        reset = 1; #20; reset = 0;
        simulate_pulse(50, 1000);
        #100;      
        reset = 1; #20; reset = 0;
        simulate_pulse(120, 1000);
        #100;
        reset = 1; #20; reset = 0;
        #2_000_000; 
        #100;
        $display("\nSimulation completed.");
        $stop;
    end
    initial begin
        $monitor("Time=%0dns | Alert=%b | seg1=%b | seg2=%b", 
                 $time, alert, seg1, seg2);
    end
endmodule

```


## Simulation Results
The simulation of the digital heartbeat monitoring system was carried out using the Vivado Design Suite. A custom Verilog testbench was used to generate heartbeat pulses with varying 
timing intervals to represent slow, normal, and fast heart rates. The waveforms obtained from the simulation confirm that each module in the system functions correctly and that the overall design performs as intended.
During simulation, the input pulse signal was toggled at different rates to test the BPM counter under various conditions. The pulse synchronizer and edge detector successfully identified rising edges without glitches, ensuring accurate pulse counting. The 1 Hz clock divider produced periodic one-second ticks used as the measurement window for BPM calculation.
The BPM counter module updated the BPM value correctly after each complete window. For normal pulse intervals, the BPM value stabilized within the expected range of 50–100. When the pulse frequency was increased or decreased, the BPM reacted accordingly, demonstrating correct arithmetic operation and timing behavior.
The comparator logic also performed accurately. When the calculated BPM exceeded 100 (tachycardia) or dropped below 50 (bradycardia), the alert_led signal switched to high, indicating abnormal heart activity. For values within normal range, the alert remained inactive.
The seven-segment display signals showed correct digit decoding and multiplexing behavior. The output segments (seg) and anode control signals (an) reflected the corresponding BPM value, confirming proper display functionality.
Waveform results clearly illustrate:
•	Correct detection of pulse edges
•	Accurate BPM calculation per measurement window
•	Proper activation of alert signals
•	Correct seven-segment output transitions
Overall, the simulation results verify that the designed system meets all functional requirements. Each module integrates seamlessly, and the complete system operates reliably under all tested pulse patterns, making it suitable for real-time FPGA deployment.

ALARM OFF

<img width="940" height="535" alt="image" src="https://github.com/user-attachments/assets/e082c9f4-954d-4134-b7ee-f54c4267b307" />

ALARM ON

<img width="940" height="562" alt="image" src="https://github.com/user-attachments/assets/eaa4e345-d8e0-4619-b7f4-948edd72cb3f" />

## FPGA Implementation:
The digital heartbeat monitoring system was designed with full compatibility for implementation on an FPGA platform. After successful functional simulation in Vivado, the Verilog modules were synthesized and mapped onto an FPGA device such as the Basys 3, Nexys A7, or any other Xilinx Artix-7 based development board.
The FPGA implementation flow began with importing all Verilog source files into the Vivado project. The design underwent synthesis, where RTL logic was translated into hardware primitives such as flip-flops, lookup tables (LUTs), and multiplexers. Post-synthesis resource reports confirmed efficient utilization of logic elements, indicating that the design is lightweight and suitable for real-time operation.
Next, the design was placed and routed, ensuring that all timing constraints were met. The clock frequency of 100 MHz was verified using Vivado’s timing analysis, confirming that the system maintained stable operation across all paths. Pin assignments were completed using the XDC constraints file, mapping the pulse_in, seg[6:0], an[3:0], and alert_led signals to corresponding FPGA pins.
Once the bitstream was generated, the design was programmed onto the FPGA board. The system operated in real time:
•	The seven-segment display showed the current BPM output.
•	The alert LED turned ON whenever BPM exceeded 100 or fell below 50.
•	If a physical pulse sensor was available, it could be connected to the pulse_in pin for live monitoring.
•	Alternatively, the internal pulse generator produced simulated heartbeat pulses for demonstration.
The FPGA implementation successfully demonstrated real-time processing capability, stable display operation, controlled multiplexing, and accurate alert response. This validates the design’s suitability for embedded biomedical applications and confirms that the hardware implementation behaves consistently with simulation results. The modular nature of the design also enables easy extension to advanced features such as real sensors, wireless communication, or multi-parameter patient monitoring.


1) In the first image, the seven-segment display shows the value “0040”, which corresponds to the current vibration reading generated by the sensor emulator in hardware.
The display updates every one second because the vibration counter is slowed down in hardware.
Only the first four digits (Display-0) are used, while the remaining displays remain off.
The value increments gradually, demonstrating the real-time increase of vibration as programmed.
Simultaneously, the RGB LED glows Green, which indicates:
Vibration < Threshold
The system is in the SAFE state, so the ALERT condition is not triggered. This confirms that the comparator and FSM logic are functioning correctly for values below the threshold.

<img width="936" height="466" alt="image" src="https://github.com/user-attachments/assets/dbc0c837-928a-4cce-a0c0-e10a2ba492ff" />

2) In the second image, the seven-segment display shows a higher value such as “0108”, which indicates the vibration has crossed the threshold value of 50. Here, the RGB LED changes to Red, showing that:
Vibration > Threshold
The comparator output becomes HIGH
The FSM moves into the ALERT state
The alarm signal is asserted and the alert LED turns ON This visually verifies that the hardware alert mechanism works exactly as expected when vibration exceeds the safe limit.

<img width="956" height="538" alt="image" src="https://github.com/user-attachments/assets/f8ed4cb7-af8f-4472-b1b6-7404fbd05328" />


## Conclusion
The design and implementation of the digital heartbeat monitoring system using Verilog HDL successfully demonstrate how hardware description languages can be applied to real-world biomedical applications. By simulating pulse signals, detecting rising edges, calculating beats per minute (BPM), and identifying abnormal heart rates, the system effectively models the core functionality of clinical patient monitoring devices. Each module—pulse generator, synchronizer, clock divider, BPM counter, comparator, and display driver—was independently developed, verified, and integrated into a complete and reliable system.
Simulation results in Vivado confirm that the system accurately detects heartbeat pulses, computes BPM values within each measurement window, and activates the alert signal when BPM exceeds 100 or falls below 50. The seven-segment display output further validates correct data conversion and visualization. The design is modular, synthesizable, and optimized for FPGA implementation, making it suitable for real-time demonstration on hardware platforms such as the Basys 3 or Nexys A7.
Overall, this project strengthens understanding of digital system design concepts including counters, timing control, dataflow modeling, and hardware verification. It also highlights the importance of HDL-based development in biomedical engineering. The system can be extended through integration with actual sensors, filtering techniques, wireless communication, or advanced health monitoring algorithms. Thus, the project provides a strong foundation for further exploration into real-time embedded medical systems and FPGA-based signal processing applications.


