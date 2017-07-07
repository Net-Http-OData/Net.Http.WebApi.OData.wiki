
    internal static class MetadataProvider
    {
        private static XNamespace EdmNs = "http://docs.oasis-open.org/odata/ns/edm";
        private static XNamespace EdmxNS = "http://docs.oasis-open.org/odata/ns/edmx";

        internal static XDocument Create(EntityDataModel entityDataModel)
        {
            var document = new XDocument(
                new XDeclaration("1.0", "utf-8", null),
                new XElement(
                    EdmxNS + "Edmx",
                    new XAttribute("Version", "4.0"),
                    new XAttribute(XNamespace.Xmlns + "edmx", EdmxNS),
                    new XElement(
                        EdmxNS + "DataServices",
                        new XElement(
                            EdmNs + "Schema",
                            new XAttribute("Namespace", entityDataModel.EntitySets.First().Value.EdmType.ClrType.Namespace),
                            GetEnumTypes(entityDataModel),
                            GetComplexTypes(entityDataModel),
                            GetEntityTypes(entityDataModel),
                            GetFunctions(entityDataModel),
                            GetActions(entityDataModel),
                            GetEntityContainer(entityDataModel),
                            GetAnnotations(entityDataModel)))));

            return document;
        }

        private static IEnumerable<XElement> GetActions(EntityDataModel entityDataModel) => Enumerable.Empty<XElement>();

        private static XElement GetAnnotations(EntityDataModel entityDataModel)
        {
            var annotations = new XElement(
                EdmNs + "Annotations",
                new XAttribute("Target", entityDataModel.EntitySets.First().Value.EdmType.ClrType.Namespace + ".DefaultContainer"),
                new XElement(EdmNs + "Annotation",
                    new XAttribute("Term", "Org.OData.Capabilities.V1.DereferenceableIDs"),
                    new XAttribute("Bool", "true")),
                new XElement(EdmNs + "Annotation",
                    new XAttribute("Term", "Org.OData.Capabilities.V1.ConventionalIDs"),
                    new XAttribute("Bool", "true")),
                new XElement(EdmNs + "Annotation",
                    new XAttribute("Term", "Org.OData.Capabilities.V1.ConformanceLevel"),
                    new XElement(EdmNs + "EnumMember", "Org.OData.Capabilities.V1.ConformanceLevelType/Minimal")),
                new XElement(EdmNs + "Annotation",
                    new XAttribute("Term", "Org.OData.Capabilities.V1.SupportedFormats"),
                    new XElement(EdmNs + "Collection",
                        new XElement(EdmNs + "String", "application/json;odata.metadata=none"),
                        new XElement(EdmNs + "String", "application/json;odata.metadata=minimal"))),
                new XElement(EdmNs + "Annotation",
                    new XAttribute("Term", "Org.OData.Capabilities.V1.AsynchronousRequestsSupported"),
                    new XAttribute("Bool", "false")),
                new XElement(EdmNs + "Annotation",
                    new XAttribute("Term", "Org.OData.Capabilities.V1.BatchContinueOnErrorSupported"),
                    new XAttribute("Bool", "false")),
                new XElement(EdmNs + "Annotation",
                    new XAttribute("Term", "Org.OData.Capabilities.V1.FilterFunctions"),
                    new XElement(EdmNs + "Collection",
                        new XElement(EdmNs + "String", "contains"),
                        new XElement(EdmNs + "String", "endswith"),
                        new XElement(EdmNs + "String", "startswith"),
                        new XElement(EdmNs + "String", "length"),
                        new XElement(EdmNs + "String", "indexof"),
                        new XElement(EdmNs + "String", "substring"),
                        new XElement(EdmNs + "String", "tolower"),
                        new XElement(EdmNs + "String", "toupper"),
                        new XElement(EdmNs + "String", "trim"),
                        new XElement(EdmNs + "String", "concat"),
                        new XElement(EdmNs + "String", "year"),
                        new XElement(EdmNs + "String", "month"),
                        new XElement(EdmNs + "String", "day"),
                        new XElement(EdmNs + "String", "hour"),
                        new XElement(EdmNs + "String", "second"),
                        new XElement(EdmNs + "String", "round"),
                        new XElement(EdmNs + "String", "floor"),
                        new XElement(EdmNs + "String", "ceiling"),
                        new XElement(EdmNs + "String", "cast"),
                        new XElement(EdmNs + "String", "isof"))));

            return annotations;
        }

        private static IEnumerable<XElement> GetComplexTypes(EntityDataModel entityDataModel)
        {
            // Any types used in the model which aren't entity sets.
            var complexTypes = entityDataModel.EntitySets
                .SelectMany(kvp => kvp.Value.EdmType.Properties)
                .Select(p => p.PropertyType)
                .OfType<EdmComplexType>()
                .Where(t => !entityDataModel.EntitySets.Any(es => es.Value.EdmType == t))
                .Distinct()
                .Select(t => new XElement(
                    EdmNs + "ComplexType",
                    new XAttribute("Name", t.Name),
                    t.Properties.Select(p => new XElement(
                        EdmNs + "Property",
                        new XAttribute("Name", p.Name),
                        new XAttribute("Type", p.PropertyType.Name),
                        new XAttribute("Nullable", "false"))))); // TODO: nullable needs to be set in model (use data annotations?)

            return complexTypes;
        }

        private static XElement GetEntityContainer(EntityDataModel entityDataModel)
        {
            var entityContainer = new XElement(
                EdmNs + "EntityContainer",
                new XAttribute("Name", "DefaultContainer"),
                    entityDataModel.EntitySets.Select(
                    kvp => new XElement(
                        EdmNs + "EntitySet",
                        new XAttribute("Name", kvp.Key),
                        new XAttribute("EntityType", kvp.Value.EdmType.ClrType.FullName),
                        new XElement(
                            EdmNs + "Annotation",
                            new XAttribute("Term", "Org.OData.Core.V1.ResourcePath"),
                            new XAttribute("String", kvp.Key)),
                        new XElement(
                            EdmNs + "Annotation",
                            new XAttribute("Term", "Org.OData.Capabilities.V1.SearchRestrictions"),
                            new XElement(
                                EdmNs + "Record",
                                new XElement(
                                    EdmNs + "PropertyValue",
                                    new XAttribute("Property", "Searchable"),
                                    new XAttribute("Bool", "true")))))));

            return entityContainer;
        }

        private static IEnumerable<XElement> GetEntityTypes(EntityDataModel entityDataModel)
        {
            var entityTypes = entityDataModel.EntitySets.Select(
                kvp => new XElement(
                    EdmNs + "EntityType",
                    new XAttribute("Name", kvp.Value.Name),
                    new XElement(
                        EdmNs + "Key",
                        new XElement(
                            EdmNs + "PropertyRef",
                            new XAttribute("Name", kvp.Value.EntityKey.Name))),
                    kvp.Value.EdmType.Properties.Select(p =>
                        new XElement(
                            EdmNs + "Property",
                            new XAttribute("Name", p.Name),
                            new XAttribute("Type", p.PropertyType.Name),
                            new XAttribute("Nullable", "false"))))); // TODO: nullable needs to be set in model (use data annotations?)

            return entityTypes;
        }

        private static IEnumerable<XElement> GetEnumTypes(EntityDataModel entityDataModel)
        {
            // Any enums defined in the model.
            var enumTypes = entityDataModel.EntitySets
                .SelectMany(kvp => kvp.Value.EdmType.Properties)
                .Select(p => p.PropertyType)
                .OfType<EdmEnumType>()
                .Distinct()
                .Select(t => new XElement(
                    EdmNs + "EnumType",
                    new XAttribute("Name", t.Name),
                    new XAttribute("UnderlyingType", EdmType.GetEdmType(Enum.GetUnderlyingType(t.ClrType)).FullName),
                    new XAttribute("IsFlags", (t.ClrType.GetCustomAttribute<FlagsAttribute>() != null).ToString()),
                    t.Members.Select(m => new XElement(
                        EdmNs + "Member",
                        new XAttribute("Name", m.Name),
                        new XAttribute("Value", m.Value.ToString())))));

            return enumTypes;
        }

        private static IEnumerable<XElement> GetFunctions(EntityDataModel entityDataModel) => Enumerable.Empty<XElement>();

        internal sealed class Utf8StringWriter : StringWriter
        {
            public override Encoding Encoding { get; } = Encoding.UTF8;
        }
    }    