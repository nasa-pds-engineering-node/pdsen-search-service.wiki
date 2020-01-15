# Overview
Most searches go through API server and don’t call Solr or other backends directly:

User -> New UI / REST Client (curl) -> PDS API Server -> NLP -> Solr, dictionaries, key-value stores / DBs, other APIs, etc.
 
# Separate Registry and Search / API components.
* Registry stores all data as is.
* Search / API component is optimized for search / data retrieval. Data from Registry is processed and stored in different DBs (Solr, key-value DBs, etc.), NLP dictionaries / models optimized for search / data retrieval.
 
# Search/API Server will support two types of searches / information retrieval. That’s what most people should use.
* Full text / Google like search. For example, “Images of asteroids” or “IR spectra of Churyumov-Gerasimenko comet”.
* Form / predefined fields based information retrieval. For example, “investigation_id=orex&instrument_id=otes&processing_level=Calibrated” 
 
# Internal (we can make it public) Databases (Solr, NLP dictionaries / models, etc.)
* Store data (pds3 data sets and pds4 data collections only) in a separate Solr collection, called “data” or similar name.
* Bundles are not searchable
* Store context products (pds4 and pds3 merged) in different Solr collections (names and list of collections TBD)
* TODO: figure out where to store Document collections (and individual document labels?). It could be either in “data” Solr collection or a separate collection.
 
# Search optimized Solr “data” collection (Internal). Subset of fields. PDS3 and PDS4 data is stored in the same fields.
* collection_type
* title
* description
* processing_level
* purpose
* science_facets (all children of “//Primary_Result_Summary/Science_Facets” + “//Citation_Information/keyword”)
* investigation_id
* instrument_host_id
* instrument_id
* target_name
* target_type
 
# NLP (Natural Language Processing):
* Will try to populate context references (investigation_id, target_name, etc.) and some other fields: 
* * "Philae Lander" = "Rosetta Lander" -> instrument_host_id=RL
* * "RDRs" -> processing_level=Calibrated
* * "crism" -> instrument_id=CRISM
 
# References / IDs
* I’m not sure where are we going to store references.
* New “data” collection uses short internal ids similar to PDS3 ids for all context products, e.g., “RL” instead of <Rosetta Lander LID>. 
* Short IDs are better for NLP dictionaries which are stored in memory. 
* Also it is easier to merge PDS3 and PDS4 products by short id. 
* Those are internal ids anyways. They can be convert to LIDs / NAIF IDs, etc., by API server when returning data to a user.
 
# PDS3 Data
* We are trying to merge PDS4 and PDS3 context products and use short internal IDs, e.g. “rosetta” instead of “urn:nasa:pds:context:investigation:mission.international_rosetta_mission”. Many key-value databases have a limit on the key size. Also NLP dictionaries are loaded into memory, so short IDs are much better. We can always map internal IDs to something else, such as PDS4 LID, PDS3 LID, or NAIF ID.
* We are trying to merge PDS3 DataSets and PDS4 Data collections and use the same Solr fields, for example,
* * "instrument_host_id" in Solr is mapped to PDS4 "//Internal_Reference[reference_type='is_instrument_host']/lid_reference". Short ID has to be extracted from LID.
* * "instrument_host_id" in Solr is mapped to PDS3 "instrument_host_id"
 
