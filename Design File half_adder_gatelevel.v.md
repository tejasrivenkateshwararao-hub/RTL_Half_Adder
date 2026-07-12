##### ***Design File: half\_adder\_gatelevel.v***



//=========================================================

// Half Adder using Gate-Level Modeling

//=========================================================



// Defines simulation time unit and precision

`timescale 1ns/1ps



// Module declaration

module half\_adder\_gatelevel(



&#x20;   // Input ports

&#x20;   input a,          // First input

&#x20;   input b,          // Second input



&#x20;   // Output ports

&#x20;   output sum,       // Sum output

&#x20;   output carry      // Carry output



);



//----------------------

// Gate Implementations

//----------------------



// XOR gate generates Sum

// Truth Table:

// 0 ^ 0 = 0

// 0 ^ 1 = 1

// 1 ^ 0 = 1

// 1 ^ 1 = 0



xor u1(sum, a, b);



// AND gate generates Carry

// Carry becomes 1 only when both inputs are 1



and u2(carry, a, b);



endmodule

