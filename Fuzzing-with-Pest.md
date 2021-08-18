> **Note:** This tutorial is to be read as a companion to the [main Zest wiki](https://github.com/rohanpadhye/jqf/wiki), and adds Pest specifics only.

## Background

**Pest** is the outcome of a student project run during the summer semester 2021 at the Dept. of Computer Science at Humboldt-Universität zu Berlin, as part of the Software Engineering II course run by Professor Lars Grunske, and Dr. Thomas Vogel.

The aim of the project was to improve the performance of Zest. Pest does so by changing the *fitness function* of the input selection during the fuzzing process, rather than the mutation algorithm itself. It calculates a performance score for inputs using a metric approximating an inversion of the metric used by PerfFuzz to detect performance hotspots.

The project was carried out by [Stephan Druskat](https://github.com/sdruskat), [Felix Leonard Heitmann](https://github.com/felhe), [Peter Wegmann](https://github.com/Bilchreis), [Lucas Yerinc](https://github.com/LucasYerinc), [Leonardo Weitz](https://github.com/PythonLimited) and Florian Kunz.

A link to the full report of the project will follow once it is submitted.

## Fuzzing performantly with Pest

### Running from the command line

1. Follow the Zest tutorial up until [**Step 5: Fuzz with Zest**](https://github.com/rohanpadhye/jqf/wiki/Fuzzing-with-Zest#step-5-fuzz-with-zest)
2. Run the **`jqf-pest`** script:
```bash
/path/to/bin/jqf-pest -c .:$(/path/to/scripts/classpath.sh) CalendarTest testLeapYear
```

### Using the Maven Plugin

To use **Pest** with the JQF Maven plugin for fuzzing, select the `pest` fuzzing engine, e.g.:

```bash
mvn jqf:fuzz -Dclass=<fully-qualified-class-name> -Dmethod=<method-name> -Dengine=pest
```
