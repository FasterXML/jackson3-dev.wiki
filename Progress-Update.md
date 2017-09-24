Here is the progress log regarding updates

# 2017

## September 2017

### Week of Sep 11th

* [JD #3](https://github.com/FasterXML/jackson3-dev/issues/2): Remove data-format functionality
* [JD #7](https://github.com/FasterXML/jackson3-dev/issues/7): Change default setting for `Date` serialization to include colon
* Start moving Java8 modules (Optionals, parameter names) into `jackson-databind`

### Week of Sep 18th

* [JD #11](https://github.com/FasterXML/jackson3-dev/issues/11): Remove `MapperFeature.USE_STD_BEAN_NAMING`
* [JD #12](https://github.com/FasterXML/jackson3-dev/issues/12): Remove `MapperFeature.AUTO_DETECT_xxx` features
* Java 8 module progress:
    * Complete datatypes (`Optional`, `Stream`) integration into `jackson-databind`
    * Initial progress wrt `parameter-names`, finding issues (which probably existed but not tested due to separation)
    * Significant refactoring of `@JsonCreator` (related to parameter-names integration work) to avoid accidental override of explicit mode annotation


