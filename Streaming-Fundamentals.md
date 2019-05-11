**2-critical things to consider**

   * Correctness (_regarding the context_)
   * Timing (_unbounded, unordered, varying event-time skew is inevitable_)
      * **Event-Time** vs Process-Time

**Data processing patterns**

   * Batch
      * fixed-size-windows
      * sessions: _dataset is collected up front into finite, fixed-size windows of bounded data that are then subdivided into dynamic session windows_
   * Streaming: _problems additional to unbounded data, you should consider also, unordered data and varying event-time skew_
      * time-agnostic 
      * approximation algorithms (top-N, streaming k-means) _process-time based and some delays implicitly occurs_
      * windowing
          * process-time windowing vs event-time windowing
          * fixed-size or session

       <br>The result may be windowing into session windows by event-time



