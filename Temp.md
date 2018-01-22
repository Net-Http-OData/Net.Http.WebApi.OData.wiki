
        internal static StringBuilder ODataContextUriBuilder(this Uri requestUri, EntitySet entitySet, SelectExpandQueryOption selectExpandQueryOption)
        {
            var contextUriBuilder = ODataContextUriBuilder(requestUri);
            contextUriBuilder.Append("#").Append(entitySet.Name);

            if (selectExpandQueryOption?.RawValue.Equals("$select=*") == true)
            {
                contextUriBuilder.Append("(*)");
            }
            else if (selectExpandQueryOption?.Properties.Count > 0)
            {
                contextUriBuilder.AppendFormat("({0})", string.Join(",", selectExpandQueryOption.Properties));
            }

            return contextUriBuilder;
        }

=========


        /// <summary>
        /// Resolves the @odata.context URI for the specified request and Entity Set and select query option.
        /// </summary>
        /// <param name="request">The HTTP request message which led to this OData request.</param>
        /// <param name="entitySet">The EntitySet used in the request.</param>
        /// <param name="selectExpandQueryOption">The select query option.</param>
        /// <returns>A <see cref="Uri"/> containing the @odata.context URI, or null if the metadata for the request is none.</returns>
        public static Uri ResolveODataContextUri(this HttpRequestMessage request, EntitySet entitySet, SelectExpandQueryOption selectExpandQueryOption)
        {
            var requestOptions = request.ReadODataRequestOptions();

            if (requestOptions.MetadataLevel == ODataMetadataLevel.None)
            {
                return null;
            }

            return new Uri(request.RequestUri.ODataContextUriBuilder(entitySet, selectExpandQueryOption).ToString());
        }

====


        [Fact]
        public void ResolveODataContextUri_WithEntitySetAndSelectExpandQueryOptionAll_ReturnsNull_IfMetadataIsNone()
        {
            TestHelper.EnsureEDM();

            var httpRequestMessage = new HttpRequestMessage(
                HttpMethod.Get,
                new Uri("http://services.odata.org/OData/Products/"));
            httpRequestMessage.Headers.Add("Accept", "application/json;odata.metadata=none");
            var entitySet = EntityDataModel.Current.EntitySets["Products"];

            var contextUri = httpRequestMessage.ResolveODataContextUri(entitySet, new SelectExpandQueryOption("$select=*", entitySet.EdmType));

            Assert.Null(contextUri);
        }

        [Fact]
        public void ResolveODataContextUri_WithEntitySetAndSelectExpandQueryOptionAll_ReturnsUri_IfMetadataIsFull()
        {
            TestHelper.EnsureEDM();

            var httpRequestMessage = new HttpRequestMessage(
                HttpMethod.Get,
                new Uri("http://services.odata.org/OData/Products/"));
            httpRequestMessage.Headers.Add("Accept", "application/json;odata.metadata=full");
            var entitySet = EntityDataModel.Current.EntitySets["Products"];

            var contextUri = httpRequestMessage.ResolveODataContextUri(entitySet, new SelectExpandQueryOption("$select=*", entitySet.EdmType));

            Assert.Equal("http://services.odata.org/OData/$metadata#Products(*)", contextUri.ToString());
        }

        [Fact]
        public void ResolveODataContextUri_WithEntitySetAndSelectExpandQueryOptionAll_ReturnsUri_IfMetadataIsMinimal()
        {
            TestHelper.EnsureEDM();

            var httpRequestMessage = new HttpRequestMessage(
                HttpMethod.Get,
                new Uri("http://services.odata.org/OData/Products/"));
            httpRequestMessage.Headers.Add("Accept", "application/json;odata.metadata=minimal");
            var entitySet = EntityDataModel.Current.EntitySets["Products"];

            var contextUri = httpRequestMessage.ResolveODataContextUri(entitySet, new SelectExpandQueryOption("$select=*", entitySet.EdmType));

            Assert.Equal("http://services.odata.org/OData/$metadata#Products(*)", contextUri.ToString());
        }

        [Fact]
        public void ResolveODataContextUri_WithEntitySetAndSelectExpandQueryOptionProperties_ReturnsNull_IfMetadataIsNone()
        {
            TestHelper.EnsureEDM();

            var httpRequestMessage = new HttpRequestMessage(
                HttpMethod.Get,
                new Uri("http://services.odata.org/OData/Products/"));
            httpRequestMessage.Headers.Add("Accept", "application/json;odata.metadata=none");
            var entitySet = EntityDataModel.Current.EntitySets["Products"];

            var contextUri = httpRequestMessage.ResolveODataContextUri(entitySet, new SelectExpandQueryOption("$select=Name,Price", entitySet.EdmType));

            Assert.Null(contextUri);
        }

        [Fact]
        public void ResolveODataContextUri_WithEntitySetAndSelectExpandQueryOptionProperties_ReturnsUri_IfMetadataIsFull()
        {
            TestHelper.EnsureEDM();

            var httpRequestMessage = new HttpRequestMessage(
                HttpMethod.Get,
                new Uri("http://services.odata.org/OData/Products/"));
            httpRequestMessage.Headers.Add("Accept", "application/json;odata.metadata=full");
            var entitySet = EntityDataModel.Current.EntitySets["Products"];

            var contextUri = httpRequestMessage.ResolveODataContextUri(entitySet, new SelectExpandQueryOption("$select=Name,Price", entitySet.EdmType));

            Assert.Equal("http://services.odata.org/OData/$metadata#Products(Name,Price)", contextUri.ToString());
        }

        [Fact]
        public void ResolveODataContextUri_WithEntitySetAndSelectExpandQueryOptionProperties_ReturnsUri_IfMetadataIsMinimal()
        {
            TestHelper.EnsureEDM();

            var httpRequestMessage = new HttpRequestMessage(
                HttpMethod.Get,
                new Uri("http://services.odata.org/OData/Products/"));
            httpRequestMessage.Headers.Add("Accept", "application/json;odata.metadata=minimal");
            var entitySet = EntityDataModel.Current.EntitySets["Products"];

            var contextUri = httpRequestMessage.ResolveODataContextUri(entitySet, new SelectExpandQueryOption("$select=Name,Price", entitySet.EdmType));

            Assert.Equal("http://services.odata.org/OData/$metadata#Products(Name,Price)", contextUri.ToString());
        }
