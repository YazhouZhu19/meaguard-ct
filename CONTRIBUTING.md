# Contributing

MeaGuard-CT is currently a manuscript-in-preparation research project. Before
opening a pull request, please:

1. keep industrial CT images, model weights, credentials, and runtime outputs
   out of Git;
2. preserve the distinction between released baseline features and paper
   roadmap items;
3. add or update tests for every behavioral change;
4. run `python -m unittest discover -s tests -v`;
5. document any change to geometry semantics, output intensity semantics, or
   candidate-selection behavior;
6. avoid claims such as "certified", "hallucination-free", "diffeomorphic", or
   "SOTA" unless the implementation and evidence support them.

Bug reports should include the software environment, image dimensions and
dtype, sanitized geometry configuration, command line, relevant manifest
fields, and a description of expected versus observed behavior. Do not attach
confidential source images or manifests containing product names or absolute
paths without authorization.
