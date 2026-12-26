# ESP32CloudflareWifi functional bug audit

2026-12-25 · [`main` at `150d9be3a487`](https://github.com/janhavelka/ESP32CloudflareWifi/commit/150d9be3a4874d4910ffdc7b46205a023f74f654)

**3 open findings** · 1 medium, 2 low

Rechecked 2026-12-26 against `e62b30d`. These findings concern the [synthetic test client](../README.md#L1-L5). The original host probe used stubbed HTTP. It establishes local output and command dispatch only.

## Original review and evidence

Serial command parser, time and WiFi setup, request and response lifecycle, synthetic batch construction, and documented ingest response contract.

Reviewed the source and local contract. Compiled and ran a C++17 host probe using the exact commandPayload, commandBatch, dispatch and loop functions with stubbed serial, batch construction and HTTP. The preview emitted accepted_seq_last=101 with zero sends. A simulated HTTP 503 also emitted accepted_seq_last=101. HTTP 200 with valid JSON containing a space after the status colon printed FAIL. An oversized line containing 90 spaces followed by batchx and a newline dispatched one POST. No firmware, hardware or live service tests were run.

[`src/main.cpp:64-99`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L64-L99) · [`src/main.cpp:132-172`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L132-L172) · [`src/main.cpp:341-407`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L341-L407) · [`src/main.cpp:438-495`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L438-L495) · [`src/main.cpp:497-626`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L497-L626) · [`src/main.cpp:628-677`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L628-L677) · [`docs/batch-ingest-message-and-replay.md:215-232`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/docs/batch-ingest-message-and-replay.md#L215-L232)

## 1. Batch preview and failed requests report an accepted sequence

**Low** · The serial output can mislead an operator about the synthetic batch. This proof of concept has no local replay queue that would discard samples on that basis.

[`src/main.cpp:584-594`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L584-L594) · [`src/main.cpp:613-625`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L613-L625) · [`docs/batch-ingest-message-and-replay.md:217-232`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/docs/batch-ingest-message-and-replay.md#L217-L232)

**Reproduction** Run payload, or run batch when the simulated HTTP request returns 503.

**Observed behavior** Both commands print accepted_seq_last using the locally generated final sequence. The preview has not sent anything, and the failed request has no acknowledgement. A serial monitor or consumer receives a misleading accepted sequence even though the response contract defines it as a durable acknowledgement boundary.

**Recommended fix** Label the local sequence seq_last and print accepted_seq_last only from a successfully validated acknowledgement.

**Regression test** Capture output for a preview, an HTTP failure, and a valid HTTP 200 acknowledgement. Assert the acknowledgement field is emitted only in the successful case and equals the returned value.

## 2. Valid accepted JSON response is reported as a failed batch

**Low** · Whitespace alone can change the displayed result. No automatic replay or queue update follows this status.

[`src/main.cpp:613-625`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L613-L625) · [`docs/batch-ingest-message-and-replay.md:217-232`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/docs/batch-ingest-message-and-replay.md#L217-L232)

**Reproduction** Return HTTP 200 with the documented accepted response formatted as JSON with a space between the status key colon and its string value.

**Observed behavior** The firmware prints batch: FAIL even though the JSON denotes an accepted ingest. The substring criterion requires an exact compact byte representation of the status property.

**Recommended fix** Parse the response as JSON and validate its top-level status and acknowledgement fields against the request.

**Regression test** Feed equivalent compact and whitespace-formatted accepted responses with the submitted batch ID and sequence. Assert both report success. Assert malformed or mismatched acknowledgements report failure.

## 3. Oversized serial line can execute a different command

**Medium** · A malformed serial command can trigger a real synthetic batch submission if WiFi, time setup and batch construction succeed.

[`src/main.cpp:21-22`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L21-L22) · [`src/main.cpp:628-650`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L628-L650) · [`src/main.cpp:665-677`](https://github.com/janhavelka/ESP32CloudflareWifi/blob/150d9be3a4874d4910ffdc7b46205a023f74f654/src/main.cpp#L665-L677)

**Reproduction** Send a single serial line consisting of 90 spaces followed by batchx and LF.

**Observed behavior** The buffer stores only the first 95 characters and silently drops x. Leading whitespace is then removed and the line dispatches `batch`. Under the probe's successful setup conditions the HTTP stub received one unintended POST.

**Recommended fix** Track overflow until the line terminator, discard the entire oversized line, and report a command-length error before processing the next line.

**Regression test** Submit the oversized line followed by a normal batch line. Verify that only the second line invokes the batch command and the oversized line produces an error.
