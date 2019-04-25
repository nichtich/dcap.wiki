Some unsorted examples of possible constraints exemplified on a simple base specification.

## Base specification

A **person** is described with data fields **name**, **occupation**, and **date-of-birth**.

*Note:* this is a very fuzzy specification without any reference to encoding, possible values, and repeatability of fields - just like the noise data we have to deal with.

### Meta-Note

Every specification comes with an implied meta-model. The common meta-model assumed here is the organization of data in records/entities, fields/properties, and values. Sometimes the same data element can be modelled as any of these meta-types. Moreover there are other ways to organize data that not always fit to this meta-model (tables, hierarchies, lists...).

## Counter-examples of constraints

* Addition of new fields (e.g. **place-of-birth**)
* Reuse for a different domain (e.g. describing non-persons)
* ...

## Examples of constraints

Rules about...

### Entities

* what counts as a person
* when two persons should be assumed to be the same or different
* ...

### Fields (aka properties)

* mandatory fields (e.g. there must be a name)
* repeatability of fields (there can be multiple occupations)
* minimum / maximum number of fields (this subsumes the previous two examples)
* possible and/or mandatory
    * subfields (e.g. given name(s) and surname(s))
    * qualifiers (e.g. occupation should be qualified with start date and possible end date) 
* dependencies between fields (e.g. occupation is only allowed if date-of-birth is known) 
* ...

### Values

* language of field values (e.g. English)
* controlled vocabularies (e.g. occupation must come from a defined list of values)
* encodings
    * character encodings (e.g. UTF-8)
    * number encodings (e.g. are leading zeroes allowed?)
    * encoding of structured values (e.g. formatting of dates)
* forbidden values (e.g. names must not contain non-printable characters)
* how to handle special values (empty string, null, undefined, unknown, questioned...)
* dependencies between field values (e.g. greater than...)
* ...

### Environment

* who is allowed to described people in data?
* how long is data expected to be valid?
* how can rules be questioned and changed?
* ...
