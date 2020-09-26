# Ecore to OML Vocabulary

## Ecore Metamodel

### ecore:EPackage
    vocabulary = new Vocabulary
    vocabulary.iri = ePackage.nsURI
    vocabulary.prefix = ePackage.name
    vocabulary.separator = #
    vocabulary.ownedImports = OWL.iri + (iris of all referenced EPackages)
    vocabulary.ownedMembers = map(ePackage.eClassifiers) + map(ePackage.eClassifiers.eStructuralFeatures)

### EClass
    if (eClass.isAbstract or eClass.isInterface and all eClass.eSuperClasses are also so)
        entity = new Aspect
    else
        entity = new Concept
    entity.name = eClass.name
    entity.ownedSpecializedTerms = map(eClass.eSuperClasses)

### EEnum
    enum = new EnumeratedScalar
    enum.name = eEnum.name
    enum.ownedLiterals = map(eEnum.literals)

### EEnumLiteral
    literal = new QuotedLiteral
    literal.value = eLiteral.name

### EDataType
    scalar = new FacetedScalar
    scalar.name = eDataType.name

### EAttribute
    property = new ScalarProperty
    property.name = eAttribute.name
    property.domain = map(eAttribute.eContainingClass)
    property.range = map(eAttribute.eAttributeType)

### EReference
    entity = new EntityRelation
    entity.name = firstCapital(eReference.name)+'Relation'
    entity.source = map(eReference.eContainingClass)
    entity.target = map(eReference.eReferenceType)
    entity.forward = new ForwardRelation
    entity.forward.name = eReference.name
    if (eReference.eOpposite != null) {
        entity.reverse = new ReversedRelation
        entity.reverse.name = eReference.eOpposite.name
    }

## Ecore Annotations

## UML Annotations

