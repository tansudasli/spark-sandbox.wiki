**2-critical things to consider**
   * Correctness 
   * Timing (unbounded, unordered, varying event-time skew)
      * **Event-Time** vs Process-Time

**Data processing patterns**
   * Bounded (traditional batch engines)
   * Unbounded (most streaming or micro-batch engines)
      * Batch
         * fixed-size-windows
         * sessions: _dataset is collected up front into finite, fixed-size windows of bounded data that are then subdivided into dynamic session windows_
      * Streaming: _problems additional to unbounded data, you should consider also, unordered data and varying event-time skew_
         * time-agnostic 
         * approximation algorithms (top-N, streaming k-means) _process-time based and some delays implicitly occurs_
         * windowing
             * event-time windowing
             * process-time windowing


