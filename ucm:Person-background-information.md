# Key Knowledge Graphs and Ontologies

> **Wikidata**: Uses the item Q5 to represent a "human" and links it using property mappings (like owl:equivalentClass or specific instance matching) to schema:Person from the Schema.org vocabulary.

> **Schema.org:** Defines Person as a primary top-level class encompassing living, dead, undead, or fictional human beings.

> **YAGO (Yet Another Great Ontology):** Integrates Wikipedia and Wikidata, utilizing formal logic via [Web Ontology Language (OWL)](https://www.w3.org/TR/owl2-primer/) to assign concrete instances of humans directly to the schema:Person class.

> **Basic Formal Ontology (BFO) / Upper Ontologies:** Treat granular taxonomic distinctions differently, placing a human in biological hierarchies while mapping social agents under a broader person or agent designation.

# Potential approach for ucm:
A stand-alone ucm:Person class

<html><head></head><body><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_0">For <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_1">social and health services<!--TgQPHd|||[]--></span>, we sit at a fascinating intersection. we need the biological definition (to track health, diagnoses, and medical treatments), but we <em style="font-style: italic; font-weight: inherit;" jsaction="" jscontroller="ABoAEd#jBqpid" data-sfc-root="ep" jsuid="ZZSCwb_2">also<!--TgQPHd|||[]--></em> need the social/legal concept of a person (to track case management, social benefits, housing, and family relationships).<!--TgQPHd|||[]--></div><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_3">Because we need both, the best approach is to combine the <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_4">Biomedical (OBO Foundry)<!--TgQPHd|||[]--></span> line of reasoning with the <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_5">Information Artifact Ontology (IAO)<!--TgQPHd|||[]--></span> and specialized socio-health ontologies.<!--TgQPHd|||[]--></div><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_6">Here is how you can extend BFO to build a robust data structure for social and health services:<!--TgQPHd|||[]--></div><h2 style="font-size: 20px; font-weight: 600;" role="heading" data-sfc-cp="" jsaction="" jscontroller="gjwZNd#ZxCkTb" data-sfc-root="ep" jsuid="ZZSCwb_7">1. The Core Extension: Separating the Body from the Persona<!--TgQPHd|||[]--></h2><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_8">In social-health systems, a human typically wears two hats: they are a biological organism receiving healthcare, and they are a legal/social entity (a client or citizen) receiving services.<!--TgQPHd|||[]--></div><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_9">Under BFO, both of these resolve to an <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_a">Independent Continuant<!--TgQPHd|||[]--></span> → <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_b">Material Entity<!--TgQPHd|||[]--></span> → <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_c">Object<!--TgQPHd|||[]--></span>:<!--TgQPHd|||[]--></div><div data-sfc-cp="" jsaction="" jscontroller="qhbHec#lPvkWe" data-sfc-root="ep" jsuid="ZZSCwb_d"><div></div><ul><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_e"><!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_f"><span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_g">The Biological Human:<!--TgQPHd|||[]--></span> You use <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_h">NCBITaxon:9606 (Homo sapiens)<!--TgQPHd|||[]--></code> from the <a href="http://obofoundry.org/ontology/ncbitaxon.html" data-sfc-cp="" jsaction="" jscontroller="SKtXpe#xR6Anb" data-sfc-root="ep" jsuid="ZZSCwb_i">NCBI Taxon Ontology<!--TgQPHd|||[]--></a> to represent the physical patient/client.<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_j"><span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_k">The Social/Legal Human:<!--TgQPHd|||[]--></span> You can use the class <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_l">Person<!--TgQPHd|||[]--></code> from the <a href="http://obofoundry.org/ontology/pco.html" data-sfc-cp="" jsaction="" jscontroller="SKtXpe#xR6Anb" data-sfc-root="ep" jsuid="ZZSCwb_m">Population and Community Health Ontology (PCO)<!--TgQPHd|||[]--></a>. PCO defines a person as a material entity that is a human being, making it perfect for tracking individuals within a community or social care system.<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_n"><!--TgQPHd|||[]--></li></ul><!--TgQPHd|||[]--></div><div style="background-color: #f4f6f7; padding: 16px; display: flex; gap: 16px; overflow-x: auto" dir="ltr" jsaction="" jscontroller="rxoZB#M4fm4d" data-sfc-root="ep" jsuid="ZZSCwb_o"><pre style="margin: 0; overflow: auto hidden"><code class="language-text"><span style="">BFO: Object
 └─ PCO: Person (or NCBITaxon:Homo sapiens)
</span></code></pre><!--TgQPHd|||[]--></div><hr style="display: block; height: 1px; border: 0; border-top: 1px solid #dcdfe5;" jsaction="" jscontroller="zJhOJc#fwBjOe" data-sfc-root="ep" jsuid="ZZSCwb_p" data-sfc-pl="|||[]"><h2 style="font-size: 20px; font-weight: 600;" role="heading" data-sfc-cp="" jsaction="" jscontroller="gjwZNd#ZxCkTb" data-sfc-root="ep" jsuid="ZZSCwb_q">2. Attaching Health Services via BFO "Processes"<!--TgQPHd|||[]--></h2><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_r">Medical care and social case management don't happen statically; they unfold over time. In BFO, these are <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_s">Occurrents<!--TgQPHd|||[]--></span> (specifically, <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_t">Processes<!--TgQPHd|||[]--></span>).<!--TgQPHd|||[]--></div><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_u">You can map health services using the <a href="https://obi-ontology.org/" data-sfc-cp="" jsaction="" jscontroller="SKtXpe#xR6Anb" data-sfc-root="ep" jsuid="ZZSCwb_v">Ontology for Biomedical Investigations (OBI)<!--TgQPHd|||[]--></a> and the Human Disease Ontology (DOID):<!--TgQPHd|||[]--></div><div data-sfc-cp="" jsaction="" jscontroller="qhbHec#lPvkWe" data-sfc-root="ep" jsuid="ZZSCwb_w"><div></div><ul><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_x"><!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_y"><span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_z">The Health Condition:<!--TgQPHd|||[]--></span> A disease or social diagnosis isn't a physical thing; it is a <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_10">BFO: Disposition<!--TgQPHd|||[]--></span> that inheres in the person.<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_11"><span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_12">The Encounter:<!--TgQPHd|||[]--></span> A clinic visit or social work interview is a <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_13">BFO: Process<!--TgQPHd|||[]--></code>. OBI defines this as a <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_14">planned process<!--TgQPHd|||[]--></code>.<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_15"><!--TgQPHd|||[]--></li></ul><!--TgQPHd|||[]--></div><div style="background-color: #f4f6f7; padding: 16px; display: flex; gap: 16px; overflow-x: auto" dir="ltr" jsaction="" jscontroller="rxoZB#M4fm4d" data-sfc-root="ep" jsuid="ZZSCwb_16"><pre style="margin: 0; overflow: auto hidden"><code class="language-text"><span style="">BFO: Process
 └─ OBI: Planned Process
     └─ OBI: Health Care Encounter / Social Service Intervention
</span></code></pre><!--TgQPHd|||[]--></div><hr style="display: block; height: 1px; border: 0; border-top: 1px solid #dcdfe5;" jsaction="" jscontroller="zJhOJc#fwBjOe" data-sfc-root="ep" jsuid="ZZSCwb_17" data-sfc-pl="|||[]"><h2 style="font-size: 20px; font-weight: 600;" role="heading" data-sfc-cp="" jsaction="" jscontroller="gjwZNd#ZxCkTb" data-sfc-root="ep" jsuid="ZZSCwb_18">3. Attaching Social Services via BFO "Roles"<!--TgQPHd|||[]--></h2><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_19">A defining feature of social services is that a person's status changes. Someone might be a "Client" today, a "Patient" tomorrow, and a "Caregiver" next week.<!--TgQPHd|||[]--></div><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_1a">BFO handles this beautifully using <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_1b">Roles<!--TgQPHd|||[]--></span> (under <em style="font-style: italic; font-weight: inherit;" jsaction="" jscontroller="ABoAEd#jBqpid" data-sfc-root="ep" jsuid="ZZSCwb_1c">Realizable Entities<!--TgQPHd|||[]--></em>). In BFO, a <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_1d">Role<!--TgQPHd|||[]--></span> is something an object <em style="font-style: italic; font-weight: inherit;" jsaction="" jscontroller="ABoAEd#jBqpid" data-sfc-root="ep" jsuid="ZZSCwb_1e">has<!--TgQPHd|||[]--></em>, but it doesn't define what the object <em style="font-style: italic; font-weight: inherit;" jsaction="" jscontroller="ABoAEd#jBqpid" data-sfc-root="ep" jsuid="ZZSCwb_1f">is<!--TgQPHd|||[]--></em>. A human can gain or lose a role without changing their fundamental identity as a human.<!--TgQPHd|||[]--></div>
BFO Subclass | Socio-Health Class | Source Ontology | Example Usage in the UCM System
-- | -- | -- | --
BFO: Role | Patient Role | OBI | A person bears this role when admitted to a health clinic.
BFO: Role | Client Role | Custom/Social | A person bears this role when receiving housing assistance.
BFO: Role | Healthcare Provider Role | OMRSE | Bears by the social worker or nurse delivering the care.

<hr style="display: block; height: 1px; border: 0; border-top: 1px solid #dcdfe5;" jsaction="" jscontroller="zJhOJc#fwBjOe" data-sfc-root="ep" jsuid="ZZSCwb_2a" data-sfc-pl="|||[]"><h2 style="font-size: 20px; font-weight: 600;" role="heading" data-sfc-cp="" jsaction="" jscontroller="gjwZNd#ZxCkTb" data-sfc-root="ep" jsuid="ZZSCwb_2b">4. Tracking Data, Case Files, and Regulations<!--TgQPHd|||[]--></h2><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_2c">Social and health services rely heavily on paperwork, assessments, social security numbers, and electronic health records. BFO handles this through the <a href="http://obofoundry.org/ontology/iao.html" data-sfc-cp="" jsaction="" jscontroller="SKtXpe#xR6Anb" data-sfc-root="ep" jsuid="ZZSCwb_2d">Information Artifact Ontology (IAO)<!--TgQPHd|||[]--></a>, which extends BFO's <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_2e">Generically Dependent Continuants<!--TgQPHd|||[]--></span>.<!--TgQPHd|||[]--></div><div data-sfc-cp="" jsaction="" jscontroller="qhbHec#lPvkWe" data-sfc-root="ep" jsuid="ZZSCwb_2f"><div></div><ul><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_2g"><!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_2h"><span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_2i">BFO: Information Content Entity (IAO)<!--TgQPHd|||[]--></span><div data-sfc-cp="" jsaction="" jscontroller="qhbHec#lPvkWe" data-sfc-root="ep" jsuid="ZZSCwb_2j"><div></div><ul><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_2k"><code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_2l">Health Record<!--TgQPHd|||[]--></code> (or <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_2m">Case File<!--TgQPHd|||[]--></code>)<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_2n"><code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_2o">Social Security Number<!--TgQPHd|||[]--></code> (an identifier)<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_2p"><code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_2q">Informed Consent Form<!--TgQPHd|||[]--></code><!--TgQPHd|||[]--></li></ul><!--TgQPHd|||[]--></div><!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_2r"><!--TgQPHd|||[]--></li></ul><!--TgQPHd|||[]--></div><h2 style="font-size: 20px; font-weight: 600;" role="heading" data-sfc-cp="" jsaction="" jscontroller="gjwZNd#ZxCkTb" data-sfc-root="ep" jsuid="ZZSCwb_2s">Putting It Together: A Social-Health Scenario<!--TgQPHd|||[]--></h2><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_2t">If a caseworker named Sarah administers a mental health assessment to a client named John, BFO organizes it like this:<!--TgQPHd|||[]--></div><div data-sfc-cp="" jsaction="" jscontroller="uae3nf#pGIJIb" data-sfc-root="ep" jsuid="ZZSCwb_2u"><div></div><ol><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_2v"><span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_2w">John<!--TgQPHd|||[]--></span> and <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_2x">Sarah<!--TgQPHd|||[]--></span> are instances of <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_2y">PCO: Person<!--TgQPHd|||[]--></code> (BFO: Object).<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_2z"><span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_30">Sarah<!--TgQPHd|||[]--></span> holds a <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_31">Social Worker Role<!--TgQPHd|||[]--></code> (BFO: Role); <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_32">John<!--TgQPHd|||[]--></span> holds a <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_33">Client Role<!--TgQPHd|||[]--></code> (BFO: Role).<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_34">The assessment meeting is a <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_35">Planned Process<!--TgQPHd|||[]--></code> (BFO: Process).<!--TgQPHd|||[]--></li><li data-sfc-cp="" jsaction="" jscontroller="uJpRZe#rJqRnf" data-sfc-root="ep" jsuid="ZZSCwb_36">The digital case note written by Sarah is an <code dir="ltr" style="background-color: #f4f6f7; border: 1px solid #f4f6f7; border-radius: 4px; padding: 2px 4px;" jsaction="" jscontroller="jM7ape#mDCHfd" data-sfc-root="ep" jsuid="ZZSCwb_37">Information Content Entity<!--TgQPHd|||[]--></code> (BFO: Generically Dependent Continuant) that <em style="font-style: italic; font-weight: inherit;" jsaction="" jscontroller="ABoAEd#jBqpid" data-sfc-root="ep" jsuid="ZZSCwb_38">is about<!--TgQPHd|||[]--></em> John's health.<!--TgQPHd|||[]--></li></ol><!--TgQPHd|||[]--></div><div style="font-weight: 400; overflow-wrap: break-word; margin: 16px 0;" data-sfc-cp="" jsaction="" jscontroller="xUgpab#A1M9vc" data-sfc-root="ep" jsuid="ZZSCwb_39">Would you like to see how to write a snippet of this in <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_3a">Turtle (TTL) syntax<!--TgQPHd|||[]--></span> using standard biomedical prefixes, or should we look at how to model a specific social-health challenge like <span style="font-weight: bold;" data-sfc-cp="" jsaction="" jscontroller="cjmLxf#dPtwvc" data-sfc-root="ep" jsuid="ZZSCwb_3b">tracking housing status or family relationships<!--TgQPHd|||[]--></span>?<!--TgQPHd|||[]--></div><div jsaction="" jscontroller="kVZO2c#SfSkjb" data-sfc-root="ep" jsuid="ZZSCwb_3c"><br><!--TgQPHd|||[]--></div><div jsaction="" jscontroller="cU6Yt#LBga0c" data-sfc-root="ep" jsuid="ZZSCwb_3d"><!--TgQPHd|||[]--></div><div jsaction="" jscontroller="cU6Yt#LBga0c" data-sfc-root="ep" jsuid="ZZSCwb_3e"><!--TgQPHd|||[]--></div></body></html>For social and health services, you actually sit at a fascinating intersection. You need the biological definition (to track health, diagnoses, and medical treatments), but you also need the social/legal concept of a person (to track case management, social benefits, housing, and family relationships).
Because you need both, the best approach is to combine the Biomedical (OBO Foundry) line of reasoning with the Information Artifact Ontology (IAO) and specialized socio-health ontologies.
Here is how you can extend BFO to build a robust data structure for social and health services:
## 1. The Core Extension: Separating the Body from the Persona
In social-health systems, a human typically wears two hats: they are a biological organism receiving healthcare, and they are a legal/social entity (a client or citizen) receiving services.
Under BFO, both of these resolve to an Independent Continuant → Material Entity → Object:

* 
* The Biological Human: You use NCBITaxon:9606 (Homo sapiens) from the [[NCBI Taxon Ontology](http://obofoundry.org/ontology/ncbitaxon.html)](http://obofoundry.org/ontology/ncbitaxon.html) to represent the physical patient/client.
* The Social/Legal Human: You can use the class Person from the [[Population and Community Health Ontology (PCO)](http://obofoundry.org/ontology/pco.html)](http://obofoundry.org/ontology/pco.html). PCO defines a person as a material entity that is a human being, making it perfect for tracking individuals within a community or social care system.
* 

BFO: Object
 └─ PCO: Person (or NCBITaxon:Homo sapiens)

------------------------------
## 2. Attaching Health Services via BFO "Processes"
Medical care and social case management don't happen statically; they unfold over time. In BFO, these are Occurrents (specifically, Processes).
You can map health services using the [[Ontology for Biomedical Investigations (OBI)](https://obi-ontology.org/)](https://obi-ontology.org/) and the Human Disease Ontology (DOID):

* 
* The Health Condition: A disease or social diagnosis isn't a physical thing; it is a BFO: Disposition that inheres in the person.
* The Encounter: A clinic visit or social work interview is a BFO: Process. OBI defines this as a planned process.
* 

BFO: Process
 └─ OBI: Planned Process
     └─ OBI: Health Care Encounter / Social Service Intervention

------------------------------
## 3. Attaching Social Services via BFO "Roles"
A defining feature of social services is that a person's status changes. Someone might be a "Client" today, a "Patient" tomorrow, and a "Caregiver" next week.
BFO handles this beautifully using Roles (under Realizable Entities). In BFO, a Role is something an object has, but it doesn't define what the object is. A human can gain or lose a role without changing their fundamental identity as a human.

| BFO Subclass | Socio-Health Class | Source Ontology | Example Usage in Your System |
|---|---|---|---|
| BFO: Role | Patient Role | OBI | A person bears this role when admitted to a health clinic. |
| BFO: Role | Client Role | Custom/Social | A person bears this role when receiving housing assistance. |
| BFO: Role | Healthcare Provider Role | [OMRSE](http://obofoundry.org/ontology/omrse.html)[](http://obofoundry.org/ontology/omrse.html) | Bears by the social worker or nurse delivering the care. |

------------------------------
## 4. Tracking Data, Case Files, and Regulations
Social and health services rely heavily on paperwork, assessments, social security numbers, and electronic health records. BFO handles this through the [[Information Artifact Ontology (IAO)](http://obofoundry.org/ontology/iao.html)](http://obofoundry.org/ontology/iao.html), which extends BFO's Generically Dependent Continuants.

* 
* BFO: Information Content Entity (IAO)
* Health Record (or Case File)
   * Social Security Number (an identifier)
   * Informed Consent Form
* 

## Putting It Together: A Social-Health Scenario
If a caseworker named Sarah administers a mental health assessment to a client named John, BFO organizes it like this:

   1. John and Sarah are instances of PCO: Person (BFO: Object).
   2. Sarah holds a Social Worker Role (BFO: Role); John holds a Client Role (BFO: Role).
   3. The assessment meeting is a Planned Process (BFO: Process).
   4. The digital case note written by Sarah is an Information Content Entity (BFO: Generically Dependent Continuant) that is about John's health.

Here is a concrete Turtle (TTL) syntax example that demonstrates how to tie a person, their roles, and an health/social service event back to BFO.
This snippet models a scenario where a human (John Doe) holds a Client Role, undergoes a Social Work Assessment, and has a Housing Instability risk identified.
## Turtle (TTL) Code Snippet

@prefix rdf:  <http://w3.org> .
@prefix rdfs: <http://w3.org> .
@prefix owl:  <http://w3.org> .
@prefix bfo:  <http://obolibrary.org_> .
@prefix pco:  <http://obolibrary.org_> .
@prefix obi:  <http://obolibrary.org_> .
@prefix ro:   <http://obolibrary.org_> .
@prefix ex:   <http://example.org> .

### 1. Class Hierarchy Extensions (Ontology Layer) ###

# A Person is a subclass of BFO Object
pco:PCO_0000031 rdfs:subClassOf bfo:0000030 . 

# A Client Role is a subclass of BFO Role
ex:ClientRole rdfs:subClassOf bfo:0000023 .

# A Social Work Assessment is a type of OBI Planned Process (under BFO Process)
ex:SocialWorkAssessment rdfs:subClassOf obi:OBI_0000011 .

# Housing Instability is a type of BFO Disposition (inheres in a person)
ex:HousingInstability rdfs:subClassOf bfo:0000016 .


### 2. Instance Data (Data Layer) ###

# John Doe as the physical person (BFO Object)
ex:JohnDoe rdf:type pco:PCO_0000031 ;
    rdfs:label "John Doe" ;
    # John possesses a specific role
    ro:0000087 ex:JohnDoesClientRole ;
    # John has a housing instability disposition
    ro:0000091 ex:JohnDoesHousingRisk .

# John's specific Client Role (BFO Role)
ex:JohnDoesClientRole rdf:type ex:ClientRole ;
    rdfs:label "John Doe's Client Role" .

# John's health/social disposition
ex:JohnDoesHousingRisk rdf:type ex:HousingInstability ;
    rdfs:label "John's Housing Instability Risk" .

# The actual service meeting (BFO Process)
ex:AssessmentEncounter_001 rdf:type ex:SocialWorkAssessment ;
    rdfs:label "Initial Intake Assessment for John Doe" ;
    # The process has John Doe as a participant
    ro:0000057 ex:JohnDoe .

------------------------------
## How this Architecture Resolves Social-Health Data Challenges
By leveraging BFO's upper structure like this, your data system avoids common data silos:

* Tracking Housing & Environment (BFO Sites): Instead of treating "homelessness" as a permanent trait of the person, BFO lets you model a person's relationship to a BFO: Site (like a shelter or an apartment). If they lack a stable connection to a residential site, they hold a temporary socio-economic disposition or role, which can change when they secure permanent housing.
* Handling Family & Social Networks (BFO History): Family structures (e.g., "John is the caregiver of Jane") can be modeled using BFO-aligned relation ontologies (like the Relation Ontology - RO). You can assert that two PCO:Person entities are bound together in a BFO:Object Aggregate (a family unit) or linked via specific socio-developmental relationships.
* Consent & Privacy Compliance: Using the Information Artifact Ontology (IAO), an individual’s privacy preferences or legal consent forms are treated as data artifacts that bind to the BFO:Process of sharing their health information between departments.

To bridge the clinical side (ICD-10/SNOMED-CT) with the social side (family relationships) under BFO, you use two different types of semantic "glue."
For medical codes, you treat them as Information Artifacts that denote real-world biological states. For family networks, you treat them as Object Aggregates linked by specific Relations.
------------------------------
## Part 1: Linking SNOMED-CT and ICD-10 to BFO
You should never map medical codes directly to BFO classes like Object. Instead, you use the Information Artifact Ontology (IAO). A medical code is an informational token that is about a real-world biological entity or process.

* ICD-10 (Diagnoses): An ICD-10 code is a Generically Dependent Continuant (an information content entity) [1] that denotes a BFO: Disposition (a disease or condition) inhering in the patient.
* SNOMED-CT (Procedures/Findings): A SNOMED procedure code is an information entity that denotes a BFO: Process (like a surgery or lab test).

## Turtle Snippet for Medical Codes

@prefix icd10: <http://hl7.org> .
@prefix snomed: <http://snomed.info> .
@prefix iao:   <http://obolibrary.org_> .

# The ICD-10 code "F32.9" (Major Depressive Disorder) is an information entity
icd10:F32.9 rdf:type iao:0000030 ; 
    rdfs:label "ICD-10: F32.9 - Major depressive disorder, unspecified" ;
    # This code "is about" John's specific biological disposition
    iao:0000136 ex:JohnDoesDepression .

# John's actual clinical condition is a BFO Disposition
ex:JohnDoesDepression rdf:type bfo:0000016 ;
    rdfs:label "John's Clinical Depression" .

------------------------------
## Part 2: Modeling Family & Social Relationships
In BFO, a family, household, or caregiving network is classified as a BFO: Object Aggregate (a material entity made up of distinct individual objects). To link the members together, you use the Relation Ontology (RO).
The RO provides standard biological and social shortcuts like has_relative, is_parent_of, or is_child_of.
## Turtle Snippet for Family Structure

@prefix ro:  <http://obolibrary.org_> .

# Define Jane Doe as another individual person
ex:JaneDoe rdf:type pco:PCO_0000031 ;
    rdfs:label "Jane Doe" ;
    # Jane has a specific caregiving role
    ro:0000087 ex:JaneDoesCaregiverRole .

# Establish the family relation between John and Jane
ex:JohnDoe ro:0002449 ex:JaneDoe . # ro:0002449 is the standard URI for 'is child of'

# Group them into a household or family unit
ex:DoeHousehold rdf:type bfo:0000027 ; # bfo:0000027 is 'Object Aggregate'
    rdfs:label "The Doe Family Unit" ;
    # The aggregate has John and Jane as its component member parts
    bfo:0000110 ex:JohnDoe ;          # bfo:0000110 is 'has part'
    bfo:0000110 ex:JaneDoe .

------------------------------
## Full Picture: Putting It All Together
Here is the complete, cohesive graph showing how a single system tracks a patient's family framework, their clinical health data, and their social service history all natively tied to BFO:

@prefix rdf:  <http://w3.org> .
@prefix rdfs: <http://w3.org> .
@prefix bfo:  <http://obolibrary.org_> .
@prefix pco:  <http://obolibrary.org_> .
@prefix iao:  <http://obolibrary.org_> .
@prefix ro:   <http://obolibrary.org_> .
@prefix icd10: <http://hl7.org> .
@prefix ex:   <http://example.org> .

### 1. THE FAMILY (Object Aggregate) ###
ex:DoeHousehold rdf:type bfo:0000027 ;
    rdfs:label "Doe Household" ;
    bfo:0000110 ex:JohnDoe ;
    bfo:0000110 ex:JaneDoe .

ex:JohnDoe rdf:type pco:PCO_0000031 ;
    rdfs:label "John Doe (Client)" ;
    ro:0002449 ex:JaneDoe ;           # John is the child of Jane
    ro:0000091 ex:JohnDoesDepression . # John possesses a health disposition

ex:JaneDoe rdf:type pco:PCO_0000031 ;
    rdfs:label "Jane Doe (Mother/Caregiver)" .

### 2. THE CLINICAL CONDITION (Disposition) ###
ex:JohnDoesDepression rdf:type bfo:0000016 ;
    rdfs:label "John's Chronic Major Depression" .

### 3. THE MEDICAL STANDARD CODE (Information Artifact) ###
ex:DiagnosticRecord_101 rdf:type iao:0000030 ;
    rdfs:label "Electronic Health Record Entry - Diagnosis" ;
    # Links the code metadata to the real-world condition
    iao:0000136 ex:JohnDoesDepression ; 
    # Standard billing/clinical concept reference
    ex:hasValidCode icd10:F32.9 .

To cleanly manage your socio-health platform, we can combine time-dependent state modeling under BFO with automated SHACL (Shapes Constraint Language) rules to validate that data from case managers satisfies your ontology standards.
------------------------------
## Part 1: Modeling Temporary Social States (Shelter Transitions)
In BFO, a person's presence in a shelter is handled by tracking spatial-temporal relations across BFO: Site (the physical space) and BFO: Occupant Role (the temporary status).
Instead of changing John's intrinsic identity, we assert that he occupies a shelter site during a specific BFO: Spatiotemporal Region.

@prefix rdf:   <http://w3.org> .
@prefix rdfs:  <http://w3.org> .
@prefix bfo:   <http://obolibrary.org_> .
@prefix pco:   <http://obolibrary.org_> .
@prefix ro:    <http://obolibrary.org_> .
@prefix xsd:   <http://w3.org> .
@prefix ex:    <http://example.org> .

# 1. The Physical Location (BFO: Site)
ex:HopeShelterSite rdf:type bfo:0000029 ; # bfo:0000029 is 'Site'
    rdfs:label "Hope Community Homeless Shelter" .

# 2. The Temporary State as a Process (BFO: Process)
ex:JohnShelterStay_004 rdf:type bfo:0000015 ; # bfo:0000015 is 'Process'
    rdfs:label "John's Shelter Stay (Sept 2026)" ;
    # The shelter site contains John during this process
    ex:occurs_at ex:HopeShelterSite ;
    ro:0000057 ex:JohnDoe ; # John is a participant
    ex:startedAt "2026-09-01T14:00:00Z"^^xsd:dateTime ;
    ex:endedAt   "2026-09-15T09:00:00Z"^^xsd:dateTime .

# 3. The Role John holds strictly during this stay
ex:ShelterResidentRole_004 rdf:type bfo:0000023 ; # bfo:0000023 is 'Role'
    rdfs:label "Temporary Shelter Resident Role" ;
    # The role inheres in John, but is only realized during the stay process
    ro:0000052 ex:JohnDoe .

------------------------------
## Part 2: Enforcing Constraints with SHACL Rules
Because social service data is often entered manually by caseworkers, you need constraints to ensure that every patient profile links correctly to a PCO Person, contains a valid ICD-10 clinical data link, and correctly charts household associations.
The following SHACL shape acts as an automated gatekeeper for your graph database:

@prefix sh:   <http://w3.org> .
@prefix pco:  <http://obolibrary.org_> .
@prefix bfo:  <http://obolibrary.org_> .
@prefix iao:  <http://obolibrary.org_> .
@prefix ro:   <http://obolibrary.org_> .
@prefix ex:   <http://example.org> .

# A shape to validate that Person data fields match our BFO architecture rules
ex:PersonSocioHealthShape
    rdf:type sh:NodeShape ;
    # This shape applies to all instances of PCO Person
    sh:targetClass pco:PCO_0000031 ; 

    # Rule 1: Every person MUST have at least one documented medical disposition/condition
    sh:property [
        sh:path ro:0000091 ;                    # ro:has_disposition
        sh:minCount 1 ;
        sh:message "Every client record must link to at least one underlying BFO clinical condition/disposition." ;
    ] ;

    # Rule 2: Household check (Ensure they are a part of an Object Aggregate)
    sh:property [
        sh:path [ sh:inversePath bfo:0000110 ] ; # Inverse of bfo:has_part (is_part_of)
        sh:minCount 1 ;
        sh:message "Client must be assigned to a household or a family Object Aggregate group." ;
    ] .

# A shape to validate that medical codes are formatted correctly via IAO
ex:MedicalCodeDataShape
    rdf:type sh:NodeShape ;
    sh:targetClass iao:0000030 ; # target Information Content Entities

    # Rule: Every medical information artifact must explicitly target a real biological condition
    sh:property [
        sh:path iao:0000136 ;                    # iao:is_about
        sh:minCount 1 ;
        sh:maxCount 1 ;
        sh:message "An information entry code must point precisely to exactly one real-world condition." ;
    ] .

## How these workflows interact in production

   1. The Event Happens: A caseworker registers John Doe into a shelter facility.
   2. The Graph updates: The system spins up an ex:JohnShelterStay process instance bounding his spatial path to the shelter's site.
   3. The Validation Fires: The SHACL engine scans the modified graph. If the caseworker forgot to link John's new housing crisis process back to a standardized information code or a tracking role, the SHACL engine flags a validation failure.

Further items to explore:
* explore how to query this complete graph using SPARQL to find clients currently in a shelter who also have a specific medical diagnosis
* see how to incorporate confidentiality/privacy markers onto these social profiles?





