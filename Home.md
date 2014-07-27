Welcome to the Xtendroid wiki!

TODO before release
- refactor out expression getting methods to AnnotationLayoutUtils(?) from
    - @Android{Activity, Fragment}
    - @CustomViewGroup
- Update all unit tests
   - @JsonProperty
   - @AndroidParcelable
   - ...
- Update documentation
- discuss @OnCreate vs. method signature matching (lifecycle methods are filtered out)
    (i.e. if method has one parameter, that is a Bundle, then plug into Activity#onCreate or Fragment#onActivityCreated or Fragment#onCreateView, reference @CustomViewGroup)
- discuss @AndroidView (since AnnotationLayoutUtils does everything already, if the layout is declared)
