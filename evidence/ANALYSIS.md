# PA2 Analysis

_Your evidence is `evidence/measurements.csv` and `evidence/throughput.svg` (from
`make measure`) and `evidence/pa2-capture.pcap`. Every number below comes from
those files and from your own profile. Formulas and their symbols are in the
PA2 brief, Section 4.3._

## Our profile and how we measured

_Paste the output of `python3 ~/csc4200-course/project/pa2/etpt_relay.py
--show-profile OWNER` (the repository owner's username), the commit `make measure` recorded, and anything
unusual about your runs._

python3 ~/csc4200-course/project/pa2/etpt_relay.py --show-profile jackson-boyett
profile for jackson-boyett: one-way delay 25 ms, bottleneck rate 4000 kbit/s, queue 100 datagrams, seed 753102297

commit measure: e0a4edc46ae39859d69593ec66900fe867479450

## Facts

_Fill in every value. Use your profile for the first five and your
measurements.csv for the last three. Decimal numbers to at least two decimal
places; units as named. Do not change the key names or the `etpt-facts` label:
a script reads this block._

```etpt-facts
profile_delay_ms: 25         # one-way delay d from your profile, ms
profile_rate_kbps: 4000        # bottleneck rate R from your profile, kbit/s
d_trans_ms: 2.08               # transmission delay of one full segment, L/R, ms
sw_predicted_kbps: 157.30        # predicted stop-and-wait goodput, kbit/s
w_fill_segments: 25.04          # window that just fills the link, segments
sw_measured_kbps: 153.70         # median goodput at W = 1, loss 0, from your CSV
plateau_kbps: 3595.20             # highest median goodput at loss 0, from your CSV
plateau_window: 32           # the W at which it occurred (on a tie, the smaller W)
```

## Q1. Your segments on the wire

_From your capture, decode the header of the SYN, of the ACK that answers it,
and of the first data segment, field by field (give the frame numbers). Then
verify the first data segment's checksum: show the one's-complement sum of the
eight 16-bit header words with CHECKSUM taken as zero, and combine it with the
payload's sum (your own code may compute that part; say so). Finally: UDP
already has a checksum, so why does ETP-T need its own? (Think about where the
relay sits.)_

Frame 1 is the SYN (sender to port 7000). Frame 2 is the same header, forwarded to port 7001. VERSION 1, FLAGS SYN (0x01), RESERVED 0, SEQ 0, ACK 0, LENGTH 0, CHECKSUM 0xfefe.

Frame 3 is the ACK that answers it (receiver to the relay). Frame 4 is that ACK forwarded back to the sender. VERSION 1, FLAGS ACK (0x02), RESERVED 0, SEQ 1, ACK 1, LENGTH 0, CHECKSUM 0xfefb. ACK 1 means the SYN (sequence 0) was accepted.

Frame 5 is the first data segment (sender to port 7000). VERSION 1, FLAGS ACK (0x02), RESERVED 0, SEQ 1, ACK 1, LENGTH 1024, CHECKSUM 0x786b.

The eight 16-bit header words, with CHECKSUM set to zero, are 0x0102 0x0000 0x0000 0x0001 0x0000 0x0001 0x0400 0x0000. Their sum is 0x0504, and it does not overflow 16 bits, so the one's-complement sum of the header is 0x0504. The 1024-byte payload is 512 words; that sum was computed with the same routine as checksum() in src/etpt.py, and it folds to 0x8290. Adding the two sums gives 0x0504 + 0x8290 = 0x8794. The one's complement is ~0x8794 = 0x786b, which is the CHECKSUM in the header. Summing the whole segment, checksum included, folds to 0xffff, so the checksum checks.

UDP's checksum does not replace this. The relay is a hop in the middle: it receives one UDP datagram and sends a new one. Each hop's UDP checksum covers only that hop, and a bit the relay flips is covered by a fresh, correct UDP checksum on the way out. The ETP-T checksum is end to end, over the segment the sender built, so the receiver still detects that corruption.

## Q2. The window and the bandwidth-delay product

_Describe your loss-0 curve. Compare it, window by window, with
min(W x stop-and-wait goodput, bottleneck capacity for file data). Where does it
stop growing, and how does that compare with w_fill_segments? Your plateau is
what fraction of the capacity line, and where does the rest go?_

File capacity is the 4000 kbit/s link carrying 1024 bytes of file data in every 1040-byte segment: 
4000×1024/1040=3938.46 kbit/s. The measured curve stays just under W times stop-and-wait goodput through 
W=16. It stops growing at W=32. That is the first window in the sweep above w_fill_segments (25.04). 
W=64 is the same plateau. W=128 falls off, which Q4 explains.The plateau, 3595.20 kbit/s, is 
3595.20/3938.46=91% of the file-data line. The other 9% is one round trip of filling the pipe: a full pipe would move 262144 bytes in 0.53 s, and the 
W=32 runs take 0.58 s. The headers are already out of the 3938 line. They are the difference between 3938 and the raw 4000 kbit/s.

## Q3. Stop-and-wait

Predicted stop-and-wait goodput is 157.30 kbit/s. Measured at 
W=1, loss 0, is 153.70. The transfer is about 2.3% slower than the formula.

The formula sends 1024 bytes of file data every 
2d+L/R=52.08 ms and nothing else. For 256 segments that is 13.33 s. The three 
W=1 runs take 13.63, 13.64, and 13.64 s. The extra 0.3 s is time that carries no file bytes: the SYN handshake, the FIN handshake, transmission of each 16-byte ACK on the reverse link, and the sender turning that ACK into the next segment.

## Q4. Loss, Go-Back-N and the queue

At W=1, 1% loss barely moves goodput and 5% loss costs about 18%, because one loss retransmits one segment. At W=32 and 
W=64, 1% loss cuts goodput roughly in half and 5% loss cuts it to about a third. Go-Back-N does that: one lost segment makes the sender retransmit every segment still outstanding, and that cost grows with the window. The retransmissions also take space on the bottleneck.

At W=128, loss 0, every run still drops. fwd_dropped_queue is 52, retransmissions is 128, and timeouts is 1, so goodput falls from 3595 to 2349.60. The queue holds 100 datagrams and the window is 128, so the opening burst overruns the drop-tail queue, one timeout fires, and Go-Back-N resends the whole window. A sender avoids that by keeping the window near the bandwidth-delay product (about 25 segments, where the loss-0 curve already flattened) instead of offering more data than the queue can store.

## Q5. The timer

At loss 0 and W≤16, srtt_ms is 52.6 to 52.8 and rto_ms is 100.0. The round trip is 2×25+2.08=52.08 ms, and the sample matches it. The computed RTO would sit near that RTT, but MIN_RTO is 100 ms, so the timer stays on the floor, about twice the round trip.

At W=64, srtt_ms is 133.1 and rto_ms is 135.6. The window is larger than the 25-segment pipe, so about 39 segments wait in the queue. 
39×2.08 ms is 81 ms of queuing, and 52+81=133 ms. The RTO leaves the floor and follows that longer, steady RTT.

Karn's rule says not to take an RTT sample from a segment that was retransmitted. The ACK may be for the first copy or the second, and treating that ambiguous delay as a sample would pull the smoothed RTT the wrong way. The timer backs off instead of trusting the sample.

A fixed RTO of 20 ms is shorter than this path's 52 ms round trip, so every segment would time out before its ACK arrived and the sender would retransmit continuously. A fixed RTO of 2 s is long enough that ACKs still arrive first, but a real loss would wait 2 s, about 40 round trips, before Go-Back-N retransmitted.
