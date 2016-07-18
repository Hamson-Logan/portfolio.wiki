HTTP URL Connection is a general-purpose, and a very lightweight HTTP client. Each HttpURLConnection is an instance that can be used to make a single request. Calling the close() methods on the InputStream or OutputStream of an HttpURLConnection after a request will free network resources associated with this instance.

an example of HttpURLConnection

` URL url = new URL("http://www.lds.org/");

   HttpURLConnection urlConnection = (HttpURLConnection) url.openConnection();

   try {

     InputStream in = new BufferedInputStream(urlConnection.getInputStream());

     readStream(in);

   } finally {

     urlConnection.disconnect();

   }`