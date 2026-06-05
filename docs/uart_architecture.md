# UART Architecture — Detailed Notes

## Baud Rate Error Analysis

For SYS_CLK_FREQ = 10 MHz and BAUD_RATE = 115200:

```
Target half-period = 10_000_000 / (115200 × 16 × 2) = 2.71...
Rounded divisor    = 3
Actual baud rate   = 10_000_000 / (3 × 32) = 104,166 bps
Baud error         = ~9.6%
```

> For production use, a higher system clock (e.g., 50 MHz or 100 MHz) significantly reduces baud rate error.

## FSM State Encoding

### Transmitter (u_xmit.v)
- `sIdle  = 3'd0`
- `sStart = 3'd1`
- `sData  = 3'd2`
- `sParity= 3'd3`
- `sStop  = 3'd4`

### Receiver (u_rec.v)
- `sIdle  = 2'd0`
- `sStart = 2'd1` (also handles data bits)
- `sParity= 2'd2`
- `sStop  = 2'd3`

## Timing Diagram — One UART Frame (TX)

```
baud_clk:  __|‾|_|‾|_|‾|_|‾|... (16x oversampled)

xmitH:     __|‾‾‾|____________  (one-cycle pulse triggers TX)

uart_tx:   ‾‾‾‾‾‾|__|‾‾‾‾‾‾‾‾‾|___...|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾
           Idle  Start   D0    D1 ...  D7         Stop
           (HIGH) (LOW)  (LSB first)             (HIGH)

xmit_active:______|‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾|_________
```

## Receiver Glitch Filter Detail

In `sIdle`, the receiver uses a 4-bit `delay` counter:
- Each baud_clk tick with RX=LOW increments `delay`
- If RX goes HIGH before `delay==15`, counter resets
- Only when `delay==15` (16 consecutive LOW ticks) does the FSM advance to `sStart`
- This rejects any glitch shorter than one full bit period
