2-critical things to consider
   * Correctness 
   * Timing (unbounded, unordered, varying event-time skew)
      * **Event-Time** vs Process-Time

Data processing patterns
   * Bounded (traditional batch engines)
   * Unbounded (most streaming or micro-batch engines)
      * Batch
         * fixed-size-windows
         * sessions: dataset is collected up front into finite, fixed-size windows of bounded data that are then subdivided into dynamic session windows
      * Streaming


