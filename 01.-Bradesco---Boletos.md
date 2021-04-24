# Descrição
Esta página te ensina a realizar a integração com a geração de boletos do banco Bradesco. (somente XML)

# Exemplo de implantação
    Bradesco bradesco = new Bradesco(payer, receiver, accountData, paymentData)
        .AddCertificate(@"C:\ecnpj.pfx", "senhaDoCertificado")
        .SetEndpoint(EEnvironment.Development)
        .Prepare("1", "2", "3"); // Tipo de operação, string espécie título e IOF respectivamente

    string resultFromBradesco = bradesco.Execute();
    Console.WriteLine(bradesco.GetJsonData());
    File.WriteAllTextAsync(@"C:\DadosParaOBradesco.json", bradesco.GetJsonData());
    File.WriteAllTextAsync(@"C:\RetornoBradesco.xml", resultFromBradesco);