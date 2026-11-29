# CQF Measures

This implementation guide describes an approach to representing electronic Clinical Quality Measures (eCQMs) using the FHIR Clinical Reasoning Module and Clinical Quality Language (CQL) in the Universal Realm. 

THe Quality Measure IG based on U.S. Realm can be found here:

[https://hl7.org/fhir/us/cqfmeasures](https://hl7.org/fhir/us/cqfmeasures)

Commits to this repository will automatically trigger a new build of the IG, which will then be published to the following location:

[http://build.fhir.org/ig/HL7/fhir-cqm](http://build.fhir.org/ig/HL7/fhir-cqm)

Build log is available here:
[http://ig-build.fhir.org.s3-website-us-east-1.amazonaws.com/logs/HL7/fhir-cqm](http://ig-build.fhir.org.s3-website-us-east-1.amazonaws.com/logs/HL7/fhir-cqm)

Full debugging information is available here:
[http://build.fhir.org/ig/HL7/fhir-cqm/debug.tgz](http://build.fhir.org/ig/HL7/fhir-cqm/debug.tgz)

## Local Build

To build locally, download the latest [IG Publisher](https://github.com/HL7/fhir-ig-publisher/releases/latest/download/publisher.jar) into the `input-cache` folder and run it from the root of the repository:

```
java -jar input-cache/publisher.jar -ig .
```

The build scripts referenced below are not committed to this repository, in line with IG Publisher policy that scripts and programs do not belong in an IG repository. If you want to use them, get them from the [sample IG](https://github.com/FHIR/sample-ig) and copy them to the root of your local clone (they are ignored by git):

  1. **_updatePublisher[.bat | .sh]** - <i>Process retrieves the current version of the IG publisher and stores it within the input-cache folder. The IG publisher is updated on a regular basis but this process does not have to be executed for every instance of the publication process.</i>

  2. **_genonce[.bat | .sh]** - <i>This initiates the publication process. Launching the .bat file (Windows) or .sh file (Unix/Mac) will launch HL7's IGPublisher program and build/publish the IG one time.</i>


## Dependencies

Before the instructions in the above "Local Build" section will work, you
need to install several primary dependencies.

### Java

Go to [http://www.oracle.com/technetwork/java/javase/downloads/](
http://www.oracle.com/technetwork/java/javase/downloads/) and download the
latest (version 8 or higher) JDK for your platform, and install it.

### Ruby

Jekyll requires Ruby version 2.1 or greater.  Depending on your operating
system, you may already have Ruby bundled with it.  Otherwise, or if you
need a newer version, go to [https://www.ruby-lang.org/en/downloads/](
https://www.ruby-lang.org/en/downloads/) for directions.

### Jekyll

Go to [https://jekyllrb.com](https://jekyllrb.com) and follow the
instructions there, for example `gem install jekyll bundler`.  The end
result of this should be that the binary "jekyll" is now in your path.