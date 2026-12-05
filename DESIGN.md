# PA2 Design — ETP-T

## 1. Architecture

`src/etpt.py` encodes and decodes segments. `src/transport_etpt.py` is the transport. `src/transport.py` imports it; the send and receive programs call only that seam. `_Conn.read` is the one wait (`recvfrom` with a timeout). `pump` handles the segment. Send state: `snd_nxt`, `snd_una`, `srtt`, `rttvar`, `rto`, and the `flight` list. Receive state: `rcv_nxt`, `rxbuf`, `held`, `peer_fin`, `peer_isn`.

## 2. Segments and the checksum

`encode` fills the 16-byte header with the checksum zero, then stores the Internet checksum of the header plus the payload. `decode` rejects a short datagram, then a bad checksum, then a bad header (version, reserved, flags, length, empty SYN/FIN payload). Checked by S07, by R03 (corrupted segments counted, not delivered), and by hand on frame 5 of the capture: header sum `0x0504`, payload `0x8290`, checksum `0x786b`.

## 3. The sender: window, timer, Go-Back-N

`set_window` (1..1024, default 8) caps `flight`. New data takes the next `snd_nxt`. A cumulative ACK moves `snd_una` only if it is strictly ahead of `snd_una` and not past `snd_nxt`; the covered prefix of `flight` is dropped. One deadline starts with the first outstanding segment, restarts after an ACK that leaves data in flight, and clears when `flight` is empty. A timeout doubles the RTO and resends every segment in `flight`. Nine timeouts in a row give up. An old or repeated ACK does not move `snd_una`. A corrupted ACK fails `decode` and is ignored.

## 4. The retransmission timeout

First sample: SRTT = R, RTTVAR = R/2. Then RTTVAR = (1−β)·RTTVAR + β·|SRTT−R| and SRTT = (1−α)·SRTT + α·R, with α = 1/8, β = 1/4. RTO = SRTT + 4·RTTVAR, clamped to 100 ms..2 s, starting at 500 ms. Only a segment that was not retransmitted is sampled (the newest ACK'd segment in `flight`; the SYN only on its first try). A timeout doubles the RTO. The next ACK of new data calls `restore_rto` and drops the backoff.

## 5. The receiver

Payload is delivered only at `rcv_nxt`, then any buffered successor is appended. The ACK number is `rcv_nxt`. Out-of-order segments are buffered (not discarded) when they are within 1024 of `rcv_nxt`, so a reordered segment can be delivered when the gap fills. Duplicates are counted and not stored. Every data or FIN segment is cumulative-ACKed. A bad checksum is counted and dropped.

## 6. Opening and closing

SYN is sequence 0. `connect` retransmits it with backoff until ACK 1 arrives, or nine tries fail. `accept` ACKs a SYN and ACKs a repeat. `close` sends FIN+ACK and retransmits until it is ACKed, waits 10 s for the peer FIN, then lingers 2 s and re-ACKs any repeated FIN. A lost SYN, FIN, or final ACK is covered by those retransmits. Starting every connection at 0 is predictable: anyone who can send a UDP datagram to the listener can inject a SYN or a low sequence number and have it accepted.

## 7. Toward the project

The same six calls work in both directions (`send_all` blocks until ACKed; `recv_exact` returns n bytes or `ConnectionClosed`). The project switches by importing `transport_etpt`. PA1 `close` assumed TCP `SHUT_WR` and a zero-length `recv`. ETP-T has no half-close: the end of data is a FIN, so the PA1 programs must finish `recv_exact` before `close`.

## 8. Testing

Beyond `make check` (30/30): one relay capture (272 segments) and the full sweep (72 runs, all intact). Bug: after a timeout the doubled RTO stuck at 2 s when reordering delayed the next good ACK. `restore_rto` recomputes it from SRTT. S03 passes with that fix.
