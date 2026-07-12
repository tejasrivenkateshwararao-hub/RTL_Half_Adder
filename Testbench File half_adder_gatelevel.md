##### ***Testbench File: half\_adder\_gatelevel\_tb.v***



// Testbench for Half Adder Gate-Level Modeling



`timescale 1ns/1ps



module half\_adder\_gatelevel\_tb;



//--------------------------------------

// Declare Inputs as reg

//--------------------------------------



reg a;

reg b;



//--------------------------------------

// Declare Outputs as wire

//--------------------------------------



wire sum;

wire carry;



//--------------------------------------

// Instantiate Design Under Test (DUT)

//--------------------------------------



half\_adder\_gatelevel uut (



&#x20;   .a(a),

&#x20;   .b(b),

&#x20;   .sum(sum),

&#x20;   .carry(carry)



);

// Apply Test Inputs



initial begin



&#x20;   // Print heading

&#x20;   $display("Gate Level Half Adder Test");

&#x20;   $display("A B | Sum Carry");

&#x20;   $display("----------------");



&#x20;   // Test Case 1

&#x20;   a = 0;

&#x20;   b = 0;

&#x20;   #10;

&#x20;   $display("%b %b | %b %b", a, b, sum, carry);



&#x20;   // Test Case 2

&#x20;   a = 0;

&#x20;   b = 1;

&#x20;   #10;

&#x20;   $display("%b %b | %b %b", a, b, sum, carry);



&#x20;   // Test Case 3

&#x20;   a = 1;

&#x20;   b = 0;

&#x20;   #10;

&#x20;   $display("%b %b | %b %b", a, b, sum, carry);



&#x20;   // Test Case 4

&#x20;   a = 1;

&#x20;   b = 1;

&#x20;   #10;

&#x20;   $display("%b %b | %b %b", a, b, sum, carry);



&#x20;   // End Simulation

&#x20;   $finish;



end



//--------------------------------------

// Generate Waveform

//--------------------------------------



initial begin



&#x20;   // Name of waveform file

&#x20;   $dumpfile("half\_adder\_gatelevel.vcd");



&#x20;   // Dump all signals

&#x20;   $dumpvars(0, half\_adder\_gatelevel\_tb);



end



endmodule

