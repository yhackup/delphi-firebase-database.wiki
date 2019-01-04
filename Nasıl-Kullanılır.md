



`var
  JsonObject: TJsonObject;
  firebase :TFirebaseDatabase;
begin
  JsonObject := TJsonObject.Create;
  firebase   := TFirebaseDatabase.Create;
  try
    firebase.ApiURL     := 'https://xxxxxxxxxx-d3847.firebaseio.com/';
    firebase.ApiKey     := 'QcdxxxxxxxxxxxxxxxxeHR5Qe0GX5';
    firebase.Koleksiyon := 'videos';

    JsonObject.AddPair('channel','DELPHİCAN');
    JsonObject.AddPair('name','yhackup');
    JsonObject.AddPair('watch','watchcode');

     Memo1.Lines.Add(
                      firebase.Save(JsonObject)
                    );
  finally
    if Assigned(JsonObject) then
       FreeAndNil(JsonObject);
    if Assigned(firebase) then
       FreeAndNil(firebase);
  end;
end;
`


