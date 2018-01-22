        private static int? ParseInt(string rawValue)
        {
            if (rawValue == null)
            {
                return null;
            }

            var equals = rawValue.IndexOf('=') + 1;
            var queryOption = rawValue.Substring(0, equals - 1);
            var value = rawValue.Substring(equals, rawValue.Length - equals);

            int integer;

            if (int.TryParse(value, out integer))
            {
                return integer;
            }

            throw new ODataException(HttpStatusCode.BadRequest, $"The value for OData query '{queryOption}' must be a non-negative numeric value.");
        }

========================


        [Fact]
        public void SkipThrowsODataExceptionForNonNumeric()
        {
            TestHelper.EnsureEDM();

            var option = new ODataQueryOptions(
                new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Customers?$skip=A"),
                EntityDataModel.Current.EntitySets["Customers"]);

            var exception = Assert.Throws<ODataException>(() => option.Skip);

            Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
            Assert.Equal("The value for OData query '$skip' must be a non-negative numeric value.", exception.Message);
        }

        [Fact]
        public void TopThrowsODataExceptionForNonNumeric()
        {
            TestHelper.EnsureEDM();

            var option = new ODataQueryOptions(
                new HttpRequestMessage(HttpMethod.Get, "http://services.odata.org/OData/Customers?$top=A"),
                EntityDataModel.Current.EntitySets["Customers"]);

            var exception = Assert.Throws<ODataException>(() => option.Top);

            Assert.Equal(HttpStatusCode.BadRequest, exception.StatusCode);
            Assert.Equal("The value for OData query '$top' must be a non-negative numeric value.", exception.Message);
        }
