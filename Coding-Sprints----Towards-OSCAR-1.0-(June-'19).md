# Coding sprint suggestions

* cleaning up our linear algebra interface
* precompiling some functionality for standard rings, e.g. ZZ, Q, Z/pZ so they start up really fast, e.g. try this for our generic HNF code
* module interface
* Flint in Factory/Singular
* BinaryBuilder for Singular.jl
* Julia testsets
* Write Group Interface for the AbstractAlgebra docs
* Defining/conformance to interfaces via test suites
* CI and Integration tests on the middle Oscar level
* Frobenius and Jordan forms for matrices
* Eigenvectors, Eignevalues, Eigenspaces, also over extensions
* Gram Schmidt Orthogonalization, diagonalisation, simultaneous diagonalisation
* change_base_ring for matrices and univariate polynomials
* extend Julia's "map" function to our matrix types
* graphical visualisation abstract/generic/concrete type hierarchy
* ordered fields: number field with fixed real embedding
* ring predicates: iseuclidean, isdomain, .... isgorenstein, isartinian + _type + _useful
* Galois groups
* localisations of Z, k[x]
* natural extensions of maps: induce_map(map, structure), induce_image(map, obj): induce the map (e.g. field automorphism) to a "derived structure", e.g. polynomials over fields (or matrices)
* jupyter output: beautiful output, e.g. exponentiation instead of caret symbols in polynomials, when Oscar objects are printed
* SLPoly = LazyPoly, SymbolicRing
* algebraic extensions of function fields
* (fractional) ideals in Z and in k[x]
* Interface to imaginary quadratic class groups in Antic C library
* Integrate Singular library caller into Singular.jl
* Remodel GAP.jl to make `MPtr` dependent on an abstract type
* Reenable Nemo coefficient rings in Singular.jl