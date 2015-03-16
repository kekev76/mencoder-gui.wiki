`public static void main(String[] args) {`
		`try{`
			`Process p = Runtime.getRuntime().exec("ping google.com");`
	
			`OutputStream fout= p.getOutputStream();`
			`OutputStream bout= new BufferedOutputStream(fout);`
			`OutputStreamWriter out = new OutputStreamWriter(bout);`
			`out.write("locals");`
			
			`InputStreamReader reader = new InputStreamReader ( p.getErrorStream() );`
			`BufferedReader buf_reader = new BufferedReader ( reader );`
			`String line;`
	
			`while ((line = buf_reader.readLine ()) != null)`
			`{`
				`System.out.println (line);`
			`}`
		`}catch(Exception e){`
			`e.printStackTrace();`
		`}`

	`}`
