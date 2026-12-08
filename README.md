# 4-BIT-RIPPLE-COUNTER

**AIM:**

To implement  4 Bit Ripple Counter using verilog and validating their functionality using their functional tables

**SOFTWARE REQUIRED:**

Quartus prime

**THEORY**

**4 Bit Ripple Counter**

A binary ripple counter consists of a series connection of complementing flip-flops (T or JK type), with the output of each flip-flop connected to the Clock Pulse input of the next higher-order flip-flop. The flip-flop holding the least significant bit receives the incoming count pulses. The diagram of a 4-bit binary ripple counter is shown in Fig. below.

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/cb4b74d4-31ab-4359-95d0-d22e67daba13)

In timing diagram Q0 is changing as soon as the negative edge of clock pulse is encountered, Q1 is changing when negative edge of Q0 is encountered(because Q0 is like clock pulse for second flip flop) and so on.

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/a573a7d6-014e-4e54-93e6-e2ac9530960b)

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/85e1958a-2fc1-49bb-9a9f-d58ccbf3663c)


**PROGRAM**

~~~
module RippleCounter4 (
    input        clk,
    input        reset,
    output reg [3:0] count
);

always @(posedge clk or posedge reset) begin
    if (reset)
        count[0] <= 1'b0;
    else
        count[0] <= ~count[0];
end

always @(negedge count[0] or posedge reset) begin
    if (reset)
        count[1] <= 1'b0;
    else
        count[1] <= ~count[1];
end

always @(negedge count[1] or posedge reset) begin
    if (reset)
        count[2] <= 1'b0;
    else
        count[2] <= ~count[2];
end

always @(negedge count[2] or posedge reset) begin
    if (reset)
        count[3] <= 1'b0;
    else
        count[3] <= ~count[3];
end

endmodule
~~~
 RegisterNumber:212224240151
*/

**RTL LOGIC FOR 4 Bit Ripple Counter**
<img width="945" height="503" alt="image" src="https://github.com/user-attachments/assets/431405a3-e7f9-4f7c-877e-c9fb5889c715" />


**TIMING DIGRAMS FOR 4 Bit Ripple Counter**
<img width="1212" height="640" alt="image" src="https://github.com/user-attachments/assets/1806a56c-ab35-4e6e-b3ce-4281aaaef110" />


**RESULTS**

Thus,The program executed sucessfully
